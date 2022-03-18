# Design
## Overall Architecture
![Architecture Diagram](architecture.png)

## Orchestrator Service
### Purpose
The main service that manages
* Deal preparation
* Deal tracking and making
* Storage Provider Ranking
### Configuration
```toml
[orchestrator]
enabled = true
bind = "127.0.0.1"
port = 3001
```
### Deal Preparation Module
#### Purpose
Manage deal preparation and [Deal Preparation Workers](#deal-preparation-worker)
#### Configuration
```toml
[orchestrator.deal_preparation]
enabled = true
db_path = "~/.singularity/deal_preparation/data.db"
```
#### Database Models - SQL
```
table workers (id, last_checked)
table dataset (id, name, path)
table dataset_scanning_request (id, dataset_id, min_size, max_size, worker_id, complete)
table dataset_preparation_request (id, dataset_id, index, files, worker_id, completed, filename, cid, commp, size)
```
#### Database routine maintenance
Spin up the background thread to remove stale information from database every hour
* Remove workers that has not been reporting health for more than an hour
* Remove `files` column data from dataset_preparation_request table when the task has completed - this may take too much disk space.
#### API - Report Health Check
**Request**
```http
GET /report_worker_health?worker_id=<worker_id>
```
**Implementation**

Update the database table `workers`

#### API - Prepare dataset
**Request**
```json
POST /prepare
{
    "name": "dataset_name",
    "path": "/mnt/dataset/path",
    "min_size": "20 GiB",
    "max_size": "30 GiB"
}
```
**Implementation**

Validate `path`, `min_size`, `max_size`. Store the request in the database table `dataset` and `dataset_scanning_request`.

**Response**
```json
200 OK
{
    "status": "accepted"
}
```

#### API - Get work
**Request**
```json
GET /poll_work?worker_id=<woker_id>
```
**Implementation**

Always start with any dataset that has not been scanned yet
* Any incomplete dataset_scanning_request that does not have an assigned worker_id
* Any incomplete dataset_scanning_request that has a worker_id that no longer reports health check
If there is no dataset that has not been scanned yet, then look for preparation requests
* Any incomplete dataset_preparation_request that does not have an assigned worker_id
* Any incomplete dataset_preparation_request that has a worker_id that is no longer reporting health checks

**Response for scanning work**
```json
{
    "id": "work_id",
    "type": "scan",
    "dataset_id": "dataset_id",
    "min_size": "1048576",
    "max_size": "33554432"
}
```
**Response for preparation work**
```json
{
    "id": "work_id",
    "type": "prepare",
    "dataset_id": "dataset_id",
    "index": 0,
    "files": [
        {
            "path": "/mnt/dataset/path/file1.mp4",
            "offset": "0",
            "length": "1048576"
        },
        ...
    ]
}
```

#### API - Report work complete - for completing scanning work
```json
POST /work_complete?worker_id=<worker_id>&work_id=<work_id>
{
    "id": "work_id",
    "type": "scan",
    "dataset_id": "dataset_id",
    "index": 0,
    "files": [
        {
            "path": "/mnt/dataset/path/file1.mp4",
            "offset": "0",
            "length": "1048576"
        },
        ...
    ],
    "final": false
}
```
#### API - Report work complete - for completing preparation work
```json
{
    "id": "work_id",
    "type": "prepare",
    "dataset_id": "dataset_id",
    "index": 0,
    "cid": "cid",
    "commp": "commp",
    "size": "1048576",
    "filename": "<cid>.car"
}
```
#### API - Get deal preparation status
**Request**
```
GET /preparation_status
```
**Response**
```json
[
    {
        "dataset_id": "id",
        "dataset_name": "name",
        "dataset_path": "path",
        "scanned": true,
        "generation_complete": 10,
        "generation_inprogress": 2,
        "generation_total": 50
    }
]
```
### Proposal Tracking Module
#### Purpose
Periodically update the status for each proposal_cid and deal_id
#### Configuration
```toml
[connection]
full_node_api = "http://127.0.0.1:1234"
full_node_token = "token"
[orchestrator.proposal_tracking]
enabled = true
db_path = "~/singularity/proposal_tracking/data.db
```
#### Database Models
```
table deals (replication_request_id, client, provider, proposal_cid, data_cid, deal_id, sector_id, expiration, status)
```
#### Implementation
Subscribe to lotus daemon chain notification
1. if a new deal has been published, check with proposal we've already sent out, record the deal_id and mark it as published
2. if a precommit message is received, check if any deal_id matches and mark it precommitted
3. if a provecommit message is received, check if it corresponds to any precommit messages and mark it alive
4. if a terminatesector message is received, check if it corresponds to any deal and mark it slashed
5. handle chain reorg

### Replication Module
#### Purpose
Ensure replication for the dataset
#### Configuration
```toml
[orchestrator.replication]
enabled = true
db_path = "~/singularity/replication/data.db
```
#### Database Models
```
table replication_requests (id, dataset_id, replicas, criteria)
```
#### Implementation
Periodically look at the replication request table
* For each replication request
* Find in proposal tracking table and get the replication factor of each archives for that request
* Find storage providers in ranking tables that satisfies the criteria
* Send deals to storage providers using deal making service
#### Implementation with bidbot route
Forward the replication request to bidbot
#### API for replication request
**Request**
```json
POST /replicate
{
    "dataset_id": "dataset_id",
    "replicas": 3,
    "criteria": [
        ["id", "in", "f0111", "f0222"],
        ["filrep.success_rate", "gt", 0.5],
    ]
}
```
#### API - Get replication status
**Request**
```
GET /replication_status
```
**Response**
```json
[
    {
        "dataset_id": "id",
        "dataset_name": "name",
        "replication_factor": 1.5,
        "replication_complete": 10,
        "replication_inprogress": 2,
        "replication_total": 50
    }
]
```

### Ranking Module
#### Purpose
Periodically get the latest stats of storage providers from Pando and report deal making stats back to Pando.
#### Integration with Pando
**TBD**
#### Integration with filrep
**TBD**
#### Configuration
```yaml
[orchestrator.ranking]
enabled = true
db_path = "~/singularity/ranking/data.db"
```
#### Database Models - NoSQL
```
storage_provider_id, filrep.success_rate, estuary.transfer_speed, ...
```
#### API - Get statistics about storage providers
This is mainly used for displaying storage providers and allow client to navigate and lookup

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
        "filrep.success_rate": 0.6,
        ...
    }
]
```

## Deal Preparation Worker
### Purpose
Every minute, poll for a task from orchestrator. See [Poll for work](#api---get-work)
* If it's a task to scan the dataset, then start scanning the dataset and respond with the file strucure within each CAR archives whever that information is ready. See [Request for completing scanning work](#api---report-work-complete---for-completing-scanning-work)
* If the task is to prepare the CAR archive, then start adding files to ipfs library and stream it out to the output directory while calculating commp at the same time. This process should not take extra memory. Output file will be named after their own cid, i.e. `<cid>.car`. Report back when the work is finished. See [Request for completing preparation work](#api---report-work-complete---for-completing-preparation-work). Also update indexer about the generated ipld dag structure. See [Indexer API - add index](#api---add-index)
* Every minute, report health to orchestrator so the orchestrator knows it is still working on the task. See [Report Health Check](#api---report-health-check)
### Configuration
```toml
[connection]
orchestrator_api = "http://127.0.0.1:3001"
indexer_api = "http://0.0.0.0:3002"
[deal_preparation_worker]
enabled = true
paralleism = 2
car_dir = "~/.singularity/cars"
```

## HTTP Hosting Service
### Purpose
A simple HTTP server that hosts the CAR files
```toml
[http_hosting_service]
enabled = true
bind = "0.0.0.0"
port = 80
car_dir = "~/.singularity/http_hosting/"
```
## Deal Making Service
### Purpose
Make deal with storage providers via boost client CLI
### Configuration
```toml
[connection]
full_node_api = "http://127.0.0.1:1234"
full_node_token = "token"
[deal_making_service]
enabled = true
bind = "127.0.0.1"
port = 3003
```
### API to make deal
**Request**
```http
POST /deal
?provider=f0xxx
&source=http://www.example.com/cid.car
&piece_size=12345
&piece_cid=bafy
&data_cid=bafy
&duration=540
&wallet_key=xxxxxx
```
**Response**
```json
{
    "status": "accepted",
    "proposal_cid": "bafy",
    "error": "none"
}
```
## Indexer Service
### Purpose
Store a mapping from dataset file path to cid, as well as the ipld selector that can be used to make a partial retrieval.
### Database Model
```
table files { dataset, index, path, cid, selector }
```
### Configuration
```toml
[indexer_service]
bind = "0.0.0.0"
port = 3002
enabled = true
db_path = "~/.singularity/indexer/data.db"
token = "some token to allow write operations"
```
### API - Query
**Request**
```json
GET /lookup?dataset_name=test_dataset&path=/path/to/a/large/file.mp4
GET /lookup?dataset_name=test_dataset&path=/path/to/a/large/folder
```
**Response for splitted folder or file**
```json
[
    {
        "cid": "cid1",
        "selector": "Links/0/Hash/Links/0/Hash"
    },
    {
        "cid": "cid2",
        "selector": "Links/0/Hash/Links/0/Hash"
    },
    ...
]
```
### API - Add Index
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