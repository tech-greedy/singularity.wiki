# Architecture
![Architecture Diagram](architecture.png)

# Design Goal
Have a modularized and simple software solution to allow both users to store and retrieve files within Filecoin storage provider network.

# Components
| Component | Responsibility | Database Collections Dependency | Other Dependency |
| -- | -- | -- | --|
| Deal Preparation Service | Accept request from client to prepare dataset. | [`ScanningRequest`](#database-model-scanningrequest), [`GenerationRequest`](#database-model-generationrequest), [`HealthCheck`](#database-model-healthcheck) | - |
| Deal Preparation Worker | Scan dataset folder, split dataset into chunks, prepare CAR files and calculate commp. | [`ScanningRequest`](#database-model-scanningrequest), [`GenerationRequest`](#database-model-generationrequest), [`HealthCheck`](#database-model-healthcheck) | - |
| Deal Making Service | A simple wrap around Boost Client CLI that can be used to send out stateless deals | [`DealState`](#database-models-dealstate) | Boost Client CLI and its dependencies |
| Deal Tracking Service | A service that updates the deal state by looking at on-chain messages | [`DealState`](#database-models-dealstate) | lotus for chain head notification |
| Powergate Integration Service | A web service that talks to powergate and track the progress of deals made through p|
| Indexer Service | Map dataset and filepath to cid, storage provider id and data model path selector so retriever can know where to download a specific file. | - |

All databases used by above services will be MongoDB service. By default, A local MongoDb service will be shipped with the software and automatically starts up. More experienced users can setup their own database and provide a connection string in the config.

Use below configuration to start the database with the service
```toml
[database]
start = true
path = "./.singularity/database"
bind = "127.0.0.1"
port = 37000
```

# Deal Preparation Service
## Purpose
The entry point of the whole service that handles user requests to prepare deal. Talks to a MongoDB database to manage the state of each request. 
## Configuration
```toml
[connection]
database = "mongodb://127.0.0.1:37000"
[deal_preparation_service]
enabled = true
bind = "127.0.0.1"
port = 3001
```
## Deal Preparation
The service will perform simple validation of the request and store the request in the database table. The preparation request is fulfilled with two steps by the Deal Preparation Workers
1. Scanning - scan the dataset to understand the folder structure and split them into chunks
2. Generation - for each chunk of the dataset, generate CAR files and compute commp

Whenever the service received a preparation request, it will insert an entry in the database collection `ScanningRequest` so a worker can poll for this task later.
### Database Model `ScanningRequest`
``` typescript
{
    id: string,
    name: string
    path: string,
    minSize: string,
    maxSize: string
    workerId: string,
    completed: boolean
}
```
### API - Create dataset preparation request
**Request**
```json
POST /prepare
{
    "name": "dataset_name",
    "path": "/mnt/dataset/path",
    "minSize": "20 GiB",
    "maxSize": "30 GiB"
}
```
### API - Pause/Resume/Remove dataset preparation request
```
POST /pause_preparation
POST /resume_preparation
POST /remove_preparation
```
### API - Get dataset preparation status
**Request**
```
GET /preparation_status
```
**Response**
```json
[
    {
        "id": "id",
        "name": "dataset_name",
        "path": "path",
        "minSize": "20 GiB",
        "maxSize": "30 GiB",
        "scanned": true,
        "generationCompleted": 10,
        "generationInprogress": 2,
        "generationTotal": 50
    }
]
```
## Worker Health Check Maintenance
The service will perioidcally check the database for any expired workerIds, all requests assigned to expired workers will have the workerId cleared so another worker can pick up the task. 

# Deal Preparation Worker
## Purpose
Poll for work to scan the dataset and generate car files.
## Configuration
```toml
[connection]
database = "mongodb://127.0.0.1:37000"
[deal_preparation_worker]
enabled = true
parallelism = 2
out_dir = "./.singularity/cars"
```
## Report Health
The worker will periodically report health to the database. If the worker failed to report health for certain period, the entry should be removed by [orchestrator service](#worker-health-check-maintenance)
### Database Model `HealthCheck`
```typescript
{
    workerId: string,
    updatedAt: Date
}
```
## Scanning Request
The worker will periodically look for `ScanningRequest` that
1. has not been completed
2. does not have assigned worker

To scan the dataset
1. perform a Glob pattern match and get all files in sorted order
2. iterate through all the files and keep accumulating file sizes into a chunk
3. Once the size of the chunk is between `minSize` and `maxSize`, start with a new chunk
4. If the size of a file is to large to put into a chunk, split the file to hit the chunk `minSize`

Once scanned, all chunks have their own list of file paths. Save the filelist within each chunk to database `GenerationRequest` table so another worker will pick up the generation request later.
### Database Model `GenerationRequest`
``` typescript
{
    id: string,
    name: string,
    path: string,
    index: number,
    fileList: {
        path: string,
        name: string,
        size: number,
        start: number,
        end: number
    }[],
    workerId: string,
    completed: boolean,
    dataCid: string,
    pieceCid: string,
    pieceSize: number
}
```
## Generation Request
The worker will periodically look for `GenerationRequest` that
1. has not been completed
2. does not have assigned worker

To generate car files and calculate commp
1. Build IPLD DAG representing the unixfs structure of the file list. [Reference code](https://github.com/filedrive-team/go-graphsplit/blob/main/chunk.go)
2. Calculate CommP using code from [stream-commp](https://github.com/filecoin-project/go-fil-commp-hashhash/tree/master/cmd/stream-commp)
3. Save the dataCid, pieceCid, pieceSize to database while removing fileList to save some space.
4. The CAR files will be generated under `out_dir` with filename `<cid>.car`. Those files will be picked up by the HTTP hosting server

# Deal Making Service
## Purpose
Send proposals over libp2p with HTTP link for storage provider to download and import.
## Implementation
It may be a simple wrapper around [Boost Client CLI](https://github.com/filecoin-project/boost/issues/278). Below API may be subject to change depending on the final implementation of Boost Client CLI. Once a deal is made, a proposalCid will be put into [`DealState`](#database-models-dealstate) and will be updated later by [Deal Tracking Service](#deal-tracking-service)
## Configuration
```toml
[deal_making_service]
enabled = true
other_boost_client_cli_options = "such as lotus connection"
```
## API - make a deal
**Request**
```json
POST /deal
{
    "wallet" : "f1xxxxxx",
    "privateKey" : "",
    "verified" : true,
    "url" : "http://example.com/bafyxxxx.car",
    "pieceSize": 256,
    "pieceCid": "bafyxxxxx",
    "dataCid": "bafyxxxxxx",
    "provider": "f01234"
}
```
**Response**
```json
{
    "proposalCid": "bafyxxxxxx"
}
```

# Deal Tracking Service
## Purpose
Periodically update the status for each proposal_cid and deal_id
## Implementation
Subscribe lotus daemon chain notification and update deal state according to [deal state spec](https://spec.filecoin.io/#section-systems.filecoin_markets.onchain_storage_market.storage_deal_states). Updated deal states will be stored in database.
* Unpublished -> Published, triggered by PublishStorageDeals
* Published -> Deleted, if sealing takes too long
* Published -> Active, after successful PreCommit and ProveCommit
* Active -> Deleted, if expired or teminated
## Configuration
```toml
[connection]
database = "mongodb://127.0.0.1:37000"
full_node_api = "http://127.0.0.1:1234"
full_node_token = "token"
[deal_tracking_service]
enabled = true
```
## Database Models `DealState`
``` typescript
{
    datasetId: string,
    datasetName: string,
    client: string,
    provider: string,
    proposalCid: string,
    dataCid: string,
    dealId: number,
    sectorId: number,
    activation: number,
    expiration: number,
    state: string
}
{
    lastHeight: number
}
```

# Replication Service
## Purpose
Entry point for the client to start replicate a prepared dataset to Filecoin storage providers. Ensure each chunk of the dataset is replicated according to client's requirement. 
## Configuration
```toml
[connection]
database = "mongodb://127.0.0.1:37000"
[replication_service]
enabled = true
bind = "127.0.0.1"
port = 3002
```
## Implementation
Stands up an API that accept replication request
### API - create replicate request
```json
POST /replicate
{
    "datasetId": "id",
    "minReplicas": 3,
    "criteria": "provider in (f0100, f0101, f0102) && success_rate > 0.5"
}
```
### API - update replicate request
```json
POST /replicate
{
    "id": "id",
    "minReplicas": 3,
    "criteria": "provider in (f0100, f0101, f0102) && success_rate > 0.5"
}
```
### API - pause/resume/remove replication request
```
POST /pause_replication
POST /resume_replication
POST /remove_replication
```
### API - get all replicate requests
```
GET /replication_status
```
**Response**
```json
[
    {
        "id": "id",
        "datasetId": "id",
        "datasetName": "name",
        "minReplicas": 3,
        "criteria": "provider in (f0100, f0101, f0102) && success_rate > 0.5",
        "status": "active",
        "replicationFactor": 1.5,
        "replicationCompleted": 10,
        "replicationInProgress": 2,
        "replicationTotal": 50
    }
]
```
## Database Model `ReplicationRequest`
```typescript
{
    id: string,
    datasetId: string,
    minReplicas: number,
    criteria: string,
    status: string
}
```
## Implementation
Periodically look at the replication request table
* For each replication request
* Find corresponding prepared dataset chunks in `GenerateionRequest` table.
* For each chunk that does not meet minReplica requirement
* Find storage providers in ranking tables that satisfy the criteria
* Send deals to storage providers using deal making service
* Speed control - assume Boost Client CLI will tell when to backoff. otherwise use something similar to TCP congestion control

## Implementation with bidbot route
Forward the replication request to bidbot auctioneer. Currently it is not clear how the API will look like, but it should be some API where we can send the HTTP url along with other options such as minimum copy of replicas and get a jobId in the response. We can later query the API again with the jobId to get the status of the replication request

# Ranking Module
## Purpose
Periodically get the latest stats of storage providers from Pando and report deal making stats back to Pando.
## Integration with Filrep/Estuary
No longer needed as Filrep will be publishing data to Pando. Only integration with Pando is required
## Integration with Pando
### Open Questions
Pando, as a pub-sub service based on libp2p, does not care about the data model of the underlying payload. It's up to the data provider and consumer to agree on a protocol for how to interprete the data transmitted. That means
1. As a consumer of data from Estuary or filrep, they need to publish a document detailing how we may consume their published data
2. As a provider of data to Panko, we will need to document how our data should be consumed and help consumers to integrate with our data. 
3. As this software gets distributed to large clients, each client will have their own peer id. Each consumer will need to discover and trust those peer ids. Since any peer can publish data to Panko, there needs to be a way to certify the peer trustworthy. One way to do that is to have an organization serving as authority, who will verify identity for large clients and publish those whitelisted peerIds. Consumer will get the list of peerIds every day and trust the data coming from those peerIds. 
## Implementation
Consume data from Pando, and update the corresponding database.
## Database Model - `ProviderMetric`
Unknown as we haven't yet seen any published data from Estuary/Filrep via Pando and how to consume them. Below is a tentative structure
```typescript
{
    provider: string
    dataProvider: string
    metricName: string
    metricValue: mixed
}
```
## Configuration
```yaml
[ranking_service]
enabled = true
```
## API - lookup storage providers with criteria
**Request**
```json
POST /ranking/lookup
{
    "limit": 100,
    "criteria": [
        ["filrep.success_rate", "gt" 0.5],
        ["filrep.available", true],
        ["id", "in", "f0111", "f0222"]
    ]
}
```
**Response**
```json
[
    {
        "id": "f0111",
        "filrep.success_rate": 0.6
    }
]
```
# HTTP Hosting Service
## Purpose
A simple HTTP server that hosts the CAR files
```toml
[http_hosting_service]
enabled = true
bind = "0.0.0.0"
port = 80
car_dir = ".singularity/cars/"
```

# Indexer Service
## Purpose
Store a mapping from dataset file path to cid, as well as the ipld selector that can be used to make a partial retrieval.
## Database Model
```typescript
{
    datasetId: string,
    datasetName: string,
    filePath: string,
    dataCid: string,
    ipldSelector: string
}
```
## Configuration
```toml
[indexer_service]
bind = "0.0.0.0"
port = 3003
enabled = true
token = "some token to allow write operations"
```
## API - query for files
**Request**
```json
GET /lookup?datasetName=test&path=/path/to/a/large/file.mp4
GET /lookup?dataset_name=test_dataset&path=/path/to/a/large/folder
```
**Response for splitted folder or file**
```json
[
    {
        "dataCid": "cid1",
        "ipldSelector": "Links/0/Hash/Links/0/Hash"
    },
    {
        "dataCid": "cid2",
        "ipldSelector": "Links/0/Hash/Links/0/Hash"
    },
    ...
]
```
### API - add Index
**Request**
```json
POST /add_index
Authorization: Bearer token
{
    "cid": "cid_of_car_file_or_folder_1",
    "dataset": "dataset_name",
    "index": 1,
    "files": [
        {
            "path": "/path/to/file/1"
        },
        {
            "path": "/path/to/large/file.mp4"
        },
        ...
    ]
}
```

## Retrieval Service
### Purpose
A light service that connects libp2p and can be used to download and merge files
### Configuration
```toml
[connection]
full_node_api = "http://127.0.0.1:1234"
full_node_token = "token"
indexer_api = "http://127.0.0.1:3002"
[retrieval_service]
enabled = true
```
### API - retrieval by path
```json
POST /retrieval
{
    "dataset": "<dataset>", 
    "path": "/a/video/file.mp4",
    "output": "/mnt/data",
    "storage_provider_preference": {
        "f0111": 100,
        "f0112": 50
    }
}
```
**Implementation**
1. Talk to indexer to get the CIDs of the path
2. Talk to cid.contract to get the list of storage providers that has those files
3. Test connection speed with storage providers
4. Make partial/full retrieval with storage providers according to connection speed or user supplied preference
5. Merge the file locally

## Client CLI
### Purpose
Interact with Orchestrator Service API to prepare deal, make replication request and monitor progress.

## Retrieval Client CLI
### Purpose
Interact with Retrieval Service to download something. It's a light wrapper around the Retrieval Service API