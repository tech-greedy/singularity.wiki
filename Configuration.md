```toml
[database]
enabled = true
path = "./.singularity/database"
bind = "127.0.0.1"
port = 37000

[connection]
database = "mongodb://127.0.0.1:37000"
full_node_api = "http://127.0.0.1:1234"
full_node_token = "token"
indexer_api = "http://127.0.0.1:3002"

[deal_preparation_service]
enabled = true
bind = "127.0.0.1"
port = 3001

[deal_preparation_worker]
enabled = true
parallelism = 2
out_dir = "./.singularity/cars"

[deal_making_service]
enabled = true
other_boost_client_cli_options = "such as lotus connection"

[deal_tracking_service]
enabled = true

[replication_service]
enabled = true
bind = "127.0.0.1"
port = 3002
http_url_prefix = "http://example.com"

[http_hosting_service]
enabled = true
bind = "0.0.0.0"
port = 80
car_dir = ".singularity/cars/"

[indexer_service]
bind = "0.0.0.0"
port = 3003
enabled = true
```