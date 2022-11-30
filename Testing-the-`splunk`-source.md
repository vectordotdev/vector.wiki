A good way to send data to the Splunk source is to use the Docker [Splunk logging driver](https://docs.docker.com/config/containers/logging/splunk/).

# Vector

Configure the source: 

```yaml
sources:
  splunk:
    type: splunk_hec
    address: 127.0.0.1:8088
    token: "nork"
    valid_tokens: [ "nork" ]
    log_namespace: false
```

# Docker

Then run [`flog`](https://github.com/mingrammer/flog) in Docker with this:

```sh
> docker run --log-driver=splunk --log-opt splunk-token=nork --log-opt splunk-url=http://localhost:8088 --log-opt splunk-format=json  mingrammer/flog -n 2
```

Change the `splunk-format` option to either `json`, `inline` or `raw` to test the different formats.