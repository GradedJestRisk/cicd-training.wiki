# Prometheus

## Concepts

Job

Instance

https://prometheus.io/docs/concepts/jobs_instances/

## Exporter

### PostgreSQL
https://github.com/prometheus-community/postgres_exporter

## Query

Operators
https://prometheus.io/docs/prometheus/latest/querying/operators/

CheatSheet
https://promlabs.com/promql-cheat-sheet/

### Filter

#### Pattern matching 
Operator is `=~`
```shell
uri=~"<PATTERN>"
```
Use RE2 pattern matching
https://github.com/google/re2/wiki/Syntax

URL
- start with `foo`
```shell
http_server_requests_seconds_count{uri=~"^(/foo).*"}
```

### Sum

On dimension, eg `uri`
```shell
sum by (uri) (http_server_requests_seconds_count {})
```

### Increase

Count metric to instantaneous : `increase`

```shell
floor(sum(increase(nginx_vts_filter_requests_total{filter=~".*ptm.*",code!='3xx'}[2m])))/120
```


## Test

https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/