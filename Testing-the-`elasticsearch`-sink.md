## Elasticsearch

Download from [here](https://www.elastic.co/downloads/elasticsearch).

Untar the download. `cd` into that folder.

Edit the config file in `config/elasticsearch.yml` to have the following settings:

```yml
http.port: 9200
xpack.security.enabled: false
xpack.security.http.ssl:
  enabled: false
xpack.security.transport.ssl:
  enabled: false
```

(Don't turn off the ssl settings if you need to test ssl...)

Then run `bin/elasticsearch`.

## Vector

Setup the following configuration in Vector:

```yml
sinks:
  out:
    type: elasticsearch
    inputs:
    - in
    endpoints:
    - http://127.0.0.1:9200
```
