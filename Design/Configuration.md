```toml
[connection]
orchestrator_url = "http://127.0.0.1:3001"
indexer_url = "http://127.0.0.1:3002"
http_hosting_url = "http://127.0.0.1:79"

[orchestrator]
enabled = true
bind = "127.0.0.1"
port = 3001
  [orchestrator.database]
  sqlite3_path = "~/.singularity/orchestrator/data.db"

[indexer]
enabled = true
bind = "0.0.0.0"
port = 3002
  [indexer.database]
  sqlite3_path = "~/.singularity/indexer/data.db"

[web_ui]
enabled = true
bind = "127.0.0.1"
port = 8080

[deal_preparation]
enabled = true
min_deal_size = "16 GiB"
max_deal_size = "32 GiB"
car_dir = "~/.singularity/car_files"
tmp_dir = "~/.singularity/tmp_dir"

[http_hosting]
enabled = true
bind = "0.0.0.0"
port = 80
car_dir = "~/.singularity/car_files"

[deal_making]
enabled = true
min_replicas = 3

[retrieval]
enabled = true

```