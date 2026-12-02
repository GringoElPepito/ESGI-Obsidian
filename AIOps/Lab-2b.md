# Etape 1

Requête 1
```
sum by (service, level) (rate({service=~".+"} | json [5m]))
```

Requête 2
```
quantile_over_time(0.95, {service="rag"} | json | unwrap latency_ms | __error__="" [5m]) by (team)
```

Requête 3
```
sum(sum_over_time({service="worker"} | json | unwrap docs_processed | __error__="" [10m]))
```
