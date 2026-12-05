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

# Etape 2x

Champ `worker_*` renvoyant un timestamp :
- worker_last_success_timestamp_seconds
- worker_documents_indexed_created

worker_last_success_timestamp_seconds -> timestamp du dernier cycle valide

```
time() - worker_last_success_timestamp_seconds
```

# Etape 3

```
Je vais vérifier que l'alerte OrionSLOQualiteTicket ne se déclenche pas. Si elle se déclenche je regarderais la Fraîcheur de l'indexation.
```

```
(sum(rate(quality_reference_checks_total{result="bad"}[15m])) / sum(rate(quality_reference_checks_total[15m]))) > 0.1 and sum(increase(quality_reference_checks_total[15m]))
```


# Etape 4
```
sum by (outcome) (count_over_time({service="worker"} | json [10m]))
```