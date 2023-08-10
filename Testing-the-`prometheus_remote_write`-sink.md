# WIP

## Grafana Agent with Mimir
```
git clone https://github.com/grafana/agent.git grafana-agent
cd /path/to/grafana-agent/example/docker-compose
docker-compose up -d

# when you are done testing, run the following command:
docker compose -f deployment/docker/docker-compose-cluster.yml stop
```

## Victoria Metrics
```
git clone https://github.com/VictoriaMetrics/VictoriaMetrics
cd VictoriaMetrics
docker compose -f deployment/docker/docker-compose-cluster.yml up -d

# when you are done testing, run the following command:
docker compose -f deployment/docker/docker-compose-cluster.yml stop
```