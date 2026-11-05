# Grafana

## Dashboard for Prometheus Postgresql exporter

Get metrics names
```shell
cat pg_exporter.json | jq '.panels[].title'
```
Get metrics names and description
```shell
cat pg_exporter.json | jq '.panels | keys[] as $k | [$k, (.[$k] .title), (.[$k] .description)]'
```
