# elasticsearch-reindex-indices

A bash script (`reindex.sh`) that reindexes every Elasticsearch index listed in `indices.txt` from a remote/old cluster into the local one, keeping the same index names.

## Prerequisites

1. Generate the index list:

   ```
   curl -s 'http://localhost:9200/_cat/indices/?h=index' > indices.txt
   ```

2. Allow the remote source in `/etc/elasticsearch/elasticsearch.yml`, then restart:

   ```
   reindex.remote.whitelist: localhost:9200
   ```

   ```
   systemctl restart elasticsearch
   ```

## Usage

Review the variables at the top of `reindex.sh` (hosts, paths), then run `bash reindex.sh`.
