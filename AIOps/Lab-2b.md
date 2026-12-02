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

# Etape 2

Champ `worker_*` renvoyant un timestamp :
- worker_last_success_timestamp_seconds
- worker_documents_indexed_created

worker_last_success_timestamp_seconds -> timestamp du dernier cycle valide

```
time() - worker_last_success_timestamp_seconds
```

