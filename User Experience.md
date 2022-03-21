# Overall User Experience
## Software Installation
As a user of this software, I can go to this project's Github release page and download the binaries for my platform and CPU architecture. Alternatively, I can also clone the Github repo and build from source with one command, i.e. `make all && sudo make install`

## Software Configuration
The software needs be run as a daemon service with a client CLI interacting with the service. The software is modularized and can choose specific modules to start with. This is beneficial if the user only wants to use a certain module of the software or the user chooses to deploy different modules to different infrastructure. A default configuration is good enough for a first time user. An example of the config file to demonstrate the modularization. For the full explanation of the configuration, see [Configuration](Configuration)
```yaml
[DealPreparation]
Enabled = true
[DealMaking]
Enabled = true
```

## Start the Daemon service
The user can run the service directly with command 
```bash
singularity run
```

## Interact with the Daemon service
The user can make a request to the Daemon API to prepare datasets, manage deals and monitor status. The user can either make a request directly, i.e. via curl
```bash
curl -X "GET" "http://127.0.0.1:3000/api/getstatus"
```
, or use the client CLI to interact with the API, i.e.
```bash
singularity get-status
```
The user can also go the the Web managemnt UI to interact with the service.

## Prepare a dataset
To prepare a dataset for dealmaking, the user needs to store the dataset in a filesystem structure and then send the path of the dataset to the service, i.e.
```bash
singularity prepare /mnt/dataset/ --name test_dataset
```

If the user has singularity service deployed to multiple servers, he will need to ensure all of them have access to the dataset folder. If the dataset already hosted on AWS S3, Azure Blob Storage or Google Cloud Storage, the user can first mount them to local filesystem using fuse tools such as [goofys](https://github.com/kahing/goofys). This eliminate the need to download the dataset from S3 first.

During this step, CAR files will be generated along with all metadata required for dealmaking. Those files will be hosted on an HTTP service to serve the car files to storage providers.

## Replicate dataset over Filecon storage providers
As soon as the dataset starts being prepared, the user can start making define dealmaking strategy for this dataset, i.e.
```bash
singularity replicate --name test_dataset --min_copies 3 --criteria "panko.success_rate > 0.90" --criteria "id in (f01111,f02222,f03333)" --from f3xxxxxxxxxxxxx
```
The above command will initiate replication process with certain storage provider selection critiria and minimum number of replicas. 

It's also possible to combine the prepare and replication requests, i.e.
```bash
singularity upload /mnt/dataset/ --name test_dataset --replicate --min_copies 3 --criteria "panko.success_rate > 0.90" --criteria "id in (f01111,f02222,f03333)" --from f3xxxxxxxxxxxxx
```

## Select storage providers
To make it easier for clients to choose the storage providers they want, below is a useful command to get storage providers that satisfy certain criterias. 
```bash
singularity storage-providers --criteria "panko.success_rate > 0.90" --criteria "id in (f01111,f02222,f03333)"
```

## Monitor Deal Status
The user can check the deal making status for the dataset, i.e.
```bash
singularity get-status --name test_dataset
```
The response will include the overall progress of deal preparation and deal making, as well as progress for individual files and archives.

## Retrieve Deals
The prerequisite of retrieval is to have singularity running with Retrieval module enabled. The end users should be able to download any part of this dataset easily via CLI. 
```bash
singularity retrieve --name test_dataset --path path/to/a/video.mp4 --output .
singularity retrieve --name test_dataset --path path/to/all/videos/ --recursive --output .
singularity retrieve --name test_dataset --cid bafyxxxxx --output .
```