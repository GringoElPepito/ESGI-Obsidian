# Sur [Prometheus](http://127.0.0.1:9090/) checker les règles suivantes:
1. 
```
sum(rate(traefik_service_requests_total{service="rag@file", code!="429"}[5m]))
```

2.
```
(
  sum(rate(traefik_service_requests_total{service="rag@file", code=~"5.."}[5m]))
  or vector(0)
)
/
sum(rate(traefik_service_requests_total{service="rag@file", code!="429"}[5m]))
```

Utilisation de requête PromQL dans Grafana

Dans Grafana Explorer choisir le moteur sous-jacent (Prometheus, Loki etc...)

champ à utiliser pour tag loki :
- service
- level
- team