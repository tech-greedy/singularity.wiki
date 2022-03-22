# Architecture
![Architecture Diagram](architecture.png)

# Design Goal
Have a modularized and simple software solution to allow both users to store and retrieve files within Filecoin storage provider network.

# Components
| Component | Responsibility | Database Collections Dependency | Other Dependency |
| -- | -- | -- | --|
| [Deal Preparation Service](#deal-preparation-service) | Accept request from client to prepare dataset. | [`ScanningRequest`](#database-model-scanningrequest), [`GenerationRequest`](#database-model-generationrequest), [`HealthCheck`](#database-model-healthcheck) | - |
| [Deal Preparation Worker](#deal-preparation-worker) | Scan dataset folder, split dataset into chunks, prepare CAR files and calculate commp. | [`ScanningRequest`](#database-model-scanningrequest), [`GenerationRequest`](#database-model-generationrequest), [`HealthCheck`](#database-model-healthcheck) | - |
| [Deal Making Service](#deal-making-service) | Wrap around Boost Client CLI that can be used to send out stateless deals | - | Boost Client CLI and its dependencies |
| [Deal Tracking Service](#deal-tracking-service) | Update the deal state by looking at on-chain messages | [`DealState`](#database-models-dealstate) | lotus for chain head notification |
| [Replication Service](#replication-service) | Replicate prepared dataset to Filecoin storage providers | [`ReplicationRequest`](#database-model-replicationrequest), [`DealState`](#database-models-dealstate), [`GenerationRequest`](#database-model-generationrequest), [`ProviderMetric`](#database-model-providermetric) | - |
| [Ranking Service](#ranking-service) | Subscribe to provider metrics published by estuary/filrep via panko | [`ProviderMetric`](#database-model-providermetric) | Panko integration with Estuary/Filrep |
| [Http Hosting Service](#http-hosting-service) | Host the generated car files | - | - |
| [Indexer Service](#indexer-service) | Map dataset and filepath to cid, storage provider id and data model path selector so retriever can know where to download a specific file. | [`DatasetFileMapping`](#database-model-datasetfilemapping) | - |

# Modularize
By default, all services will be run on a single host and uses the same database. However, all of above components can be run on different host as long as they are connecting to the database that contains the collections they need. 

Below table summarizes the behavior when certain component is disabled and what can be a substition for a disabled component.

| Component | Behavior when disabled | Substitution |
| -- | -- | -- |
| Deal Preparation Service | No new dataset preparation request is accepted. Current request will continue until finishes. | - |
| Deal Preparation Worker | Dataset preparation will be paused until a new worker joins. | Can scale up and down any time |
| Deal Making Service | Not able to send out any deals. Existing deal tracking will continue to work. | Any tool that can be used to make deal with HTTP link |
| Deal Tracking Service | Not able to update state for deals that is being sent out. Deal will still be made to storage providers who have not been proposed before. | This can be substituted by a centralized deal state cloud service |
| Replication Service | Not able to send out any deals. Existing deal tracking will continue to work. | - |
| Ranking Service | Not able to get latest metrics about storage provider. Current selection criteria will continue to work with stale data. | Any solution that update provider metrics to underlying database |
| Http Hosting Service | Storage provider will not be able to download the CAR file. | Any HTTP hosting solution |
| Indexer Service | Users are not able to retrieve by file path. Retrieve by CID will continue to work. | Any queryable database solution |

# Database
All databases used by above services will be MongoDB service. By default, A local MongoDb service will be shipped with the software and automatically starts up. More experienced users can setup their own database and provide a connection string in the config.

Use below configuration to start the database with the service
```toml
[database]
enabled = true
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
    id: string, // auto generated 
    name: string // database name, provided by the client
    path: string, // path of the database, provided by the client
    minSize: string, // min size of the CAR archive, default to 0.6 * deal size
    maxSize: string, // max size of the CAR archive, default to 0.9 * deal size
    workerId: string, // worker assigned to this task
    status: string // active, paused, removed, completed
}
```
### API - Create dataset preparation request
**Request**
```
POST /preparation/new
{
    "name": "dataset_name",
    "path": "/mnt/dataset/path",
    "dealSize": "32 GiB", --> must be power of 2.
    "minSize": "20 GiB", --> optional
    "maxSize": "30 GiB" --> optional
}
```
**Response**
```json
{
    "id": "xxxxx"
}
```
Once a preparation request is created, it cannot be updated.
### API - Pause/Resume/Remove dataset preparation request
```
POST /preparation/pause
POST /preparation/resume
POST /preparation/remove
{
    "id": "dataset_scanning_request_id"
}
```
### API - Get all dataset preparation requests
**Request**
```
GET /preparation/list
```
**Response**
```json
[
    {
        "id": "id",
        "name": "dataset_name",
        "path": "path",
        "dealSize": "32 GiB",
        "minSize": "20 GiB",
        "maxSize": "30 GiB",
        "scanningStatus": "active",
        "generationCompleted": 10,
        "generationInprogress": 2,
        "generationTotal": 50
    }
]
```
### API - Get details for a preparation request
**Request**
```
GET /preparation/status
{
    "id": "dataset_scanning_request_id"
}
```
**Response**
```json
{
        "id": "id",
        "name": "dataset_name",
        "path": "path",
        "dealSize": "32 GiB",
        "minSize": "20 GiB",
        "maxSize": "30 GiB",
        "scanningStatus": "active",
        "generationCompleted": 10,
        "generationInprogress": 2,
        "generationTotal": 50,
        "generationRequests": [
            {
                "id": "id",
                "index": 0,
                "workerId": "xxx",
                "status": "active",
                "dataCid": "bafy",
                "pieceCid": "bafy",
                "pieceSize": 1024
            }
            ...
        ]
}
```
### API - Get file list for a specific generation request
**Request**
```
GET /generation/status
{
    "id": "dataset_generation_request_id"
}
```
**Response**
```json
{
    "id": "id",
    "name": "name",
    "path": "path",
    "index": 0,
    "fileList": [
        {
            "path": "/path/to/file1.mp4",
            "name": "file1.mp4",
            "size": 4096,
            "start": 0,
            "end": 2048
        },
        ...
    ],
    "workerId": "xxx",
    "status": "active",
    "dataCid": "bafy",
    "pieceCid": "bafy",
    "pieceSize": 1024
}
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
    workerId: string, // uuid generated during worker startup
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
    id: string, // auto generated
    name: string, // dataset name
    path: string, // dataset path
    index: number, // the index of the chunk for that dataset
    fileList: { // list of files to include in this chunk
        path: string,
        name: string,
        size: number,
        start: number, 
        end: number // both start and end being non zero indicates partial file
    }[],
    workerId: string, // assigned worker
    state: string, // active, paused, removed, completed
    dataCid: string, // root cid of ipld
    pieceCid: string, // commp
    pieceSize: number // deal size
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
It may be a simple wrapper around [Boost Client CLI](https://github.com/filecoin-project/boost/issues/278). Below API may be subject to change depending on the final implementation of Boost Client CLI. Once a deal is made, a proposalCid will be returned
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
    client: string,
    provider: string,
    proposalCid: string,
    dataCid: string,
    dealId: number,
    sectorId: number,
    activation: number,
    expiration: number,
    state: string // proposed, published, active, slashed
}
{
    lastHeight: number // to track which height to resume when coming back online
}
```
## Open Question
How to handle chain reorganization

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
http_url_prefix = "http://example.com" // This will send out deal with URL http://example.com/bafyxxxx.car
```
## Implementation
Stands up an API that accept replication request
### API - create replicate request
**Request**
```json
POST /replication/new
{
    "datasetId": "id",
    "minReplicas": 3,
    "criteria": "provider in (f0100, f0101, f0102) && success_rate > 0.5",
    "client": "client",
}
```
### API - update replicate request
**Request**
```json
POST /replication/update
{
    "id": "id",
    "minReplicas": 3,
    "criteria": "provider in (f0100, f0101, f0102) && success_rate > 0.5",
    "client": "client",
}
```
### API - pause/resume/remove replication request
**Request**
```
POST /replication/pause
POST /replication/resume
POST /replication/remove
```
### API - get all replicate requests
**Request**
```
GET /replication/list
```
**Response**
```json
[
    {
        "id": "id",
        "datasetId": "id",
        "minReplicas": 3,
        "client": "client",
        "criteria": "provider in (f0100, f0101, f0102) && success_rate > 0.5",
        "status": "active",
        "replicationFactor": 1.5,
        "replicationCompleted": 10,
        "replicationInProgress": 2,
        "replicationTotal": 50
    }
]
```
### API - get replicate request details
**Request**
```
GET /replication/status
{
    "id": "replication_request_id"
}
```
**Response**
```json
{
    "id": "id",
    "datasetId": "id",
    "minReplicas": 3,
    "client": "client",
    "criteria": "provider in (f0100, f0101, f0102) && success_rate > 0.5",
    "status": "active",
    "replicationFactor": 1.5,
    "replicationCompleted": 10,
    "replicationInProgress": 2,
    "replicationTotal": 50,
    "replicationDetails": [
        {
            "generationRequestId": "id",
            "index": 0,
            "dataCid": "bafy",
            "pieceCid": "bafy",
            "pieceSize": 1024,
            "deals": [
                {
                    "client" : "client",
                    "provider": "provider",
                    "proposalCid": "proposalCid",
                    "dataCid" : "dataCid",
                    "dealId": "dealId",
                    "sectorId": "sectorId",
                    "activation" : 123123,
                    "expiration" : 123123,
                    "state": "published"
                }
                ...
            ]
            ...
        }
    ]
}
```

## Database Model `ReplicationRequest`
```typescript
{
    id: string,
    datasetId: string,
    minReplicas: number,
    criteria: string,
    client: string,
    status: string // active, paused, removed, completed
}
```
## Implementation
Periodically look at the replication request table
* For each replication request
* Find corresponding prepared dataset chunks in `GenerationRequest` table.
* Look for deals for each Chunk in `DealState` table, and for those that do not meet minReplica requirement
* Find storage providers in `ProviderMetric` tables that satisfy the criteria
* Send deals to storage providers using [Deal Making Service](#deal-making-service)

## Implementation with bidbot route
Forward the replication request to bidbot auctioneer. Currently it is not clear how the API will look like, but it should be some API where we can send the HTTP url along with other options such as minimum copy of replicas and get a jobId in the response. We can later query the API again with the jobId to get the status of the replication request

## Open Question
* Speed control - does Boost Client CLI tell whether to backoff
* Priced deals - do we need it

# Ranking Service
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
## Database Model `ProviderMetric`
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
## Database Model `DatasetFileMapping`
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
```
## API - query for files
**Request**
```json
GET /lookup?datasetName=test&path=/path/to/a/large/file.mp4
GET /lookup?datasetName=test_dataset&path=/path/to/a/large/folder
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

# Client CLI
## Purpose
A light CLI tool that wraps around APIs above
## Configuration
```toml
[connection]
deal_preparation_service = "http://127.0.0.1:3001"
replication_service = "http://127.0.0.1:3002"
```
## Command - examples
```toml
$ sin preparation start --name <name> --path <path> --deal-size 2GiB
Accepted. dataset-id: 1234
$ sin preparation pause <dataset_id>
$ sin preparation resume <dataset_id>
$ sin preparation remove <dataset_id>
$ sin preparation list
$ sin preparation status <dataset_id>

$ sin replication start --dataset-id <dataset_id> --minReplicas <number> --criteria <criteria>
Accepted. replication request-id: 5678
$ sin replication update <request_id>
$ sin replication pause <request_id>
$ sin replication resume <request_id>
$ sin replication remove <request_id>
$ sin replication list
$ sin replication status <request_id>

$ sin provider lookup --id id1,id2,id3 --criteria <criteria>
```

# Retrieval CLI
## Purpose
A CLI tool that connects to libp2p and can be used to download and merge files
## Configuration
```toml
[connection]
full_node_api = "http://127.0.0.1:1234"
full_node_token = "token"
indexer_api = "http://127.0.0.1:3002"
```
## Command - Retrieve file by path
```bash
sin retrieve --name dataset --path /a/video/file.mp4 --output . [--provider f0xxxx]
```
**Implementation**
1. Talk to indexer to get the CIDs of the path
2. Talk to cid.contract to get the list of storage providers that has those files
3. Test connection speed with storage providers
4. Make partial/full retrieval with storage providers according to connection speed or user supplied preference
5. Merge the file locally
