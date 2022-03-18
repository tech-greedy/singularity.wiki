```toml
[connection]
orchestrator_url = "http://127.0.0.1:3001"
indexer_url = "http://127.0.0.1:3002"
http_hosting_url = "http://127.0.0.1:80"
full_node_api = "http://127.0.0.1:1234"
full_node_token = "token"
database_url = "http://127.0.0.1/27017"

[orchestrator]
enabled = true
bind = "127.0.0.1"
port = 3001
[orchestrator.database]
path = "~/.singularity/orchestrator/database"
bind = "127.0.0.1"
port = 27017

[orchestrator.deal_preparation]
enabled = true

[orchestrator.proposal_tracking]
enabled = true

[orchestrator.replication]
enabled = true

[orchestrator.ranking]
enabled = true

[deal_preparation_worker]
enabled = true
paralleism = 2
car_dir = "~/.singularity/cars"

[http_hosting_service]
enabled = true
bind = "0.0.0.0"
port = 80
car_dir = "~/.singularity/http_hosting/"

[deal_making_service]
enabled = true
bind = "127.0.0.1"
port = 3003

[indexer_service]
bind = "0.0.0.0"
port = 3002
enabled = true
token = "some token to allow write operations"
[indexer_service.database]
path = "~/.singularity/indexer/database"
bind = "127.0.0.1"
port = 27018

[web_ui]
enabled = true
bind = "127.0.0.1"
port = 8080

[retrieval_service]
enabled = true
```