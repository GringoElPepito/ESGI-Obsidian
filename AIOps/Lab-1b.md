# Sur [Prometheus](http://127.0.0.1:9090/) checker les règles suivantes:
1. 
```
sum(rate(traefik_service_requests_total{service="rag@file", code!="429"}[5m]))
```

2.
```
sum(rate(traefik_service_requests_total{service="rag@file", code=~"5.."}[8m]))
```