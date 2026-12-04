a durée moyenne de chaque étape de `rag` sur la dernière minute entre 1 & 1.2 :

le p95 de la durée de la gateway, par backend et par route :
- ollama - completion -> =~9.5 - 10s (Miguel) ou 0s (Julien)
- ollama - embedding -> entre 2 et 4s
- simule - completion -> 2s
- simule - embedding -> 0s

Temps transation DB =~ 0.0005s


Plus long span -> 1.25s POST sur /api/chat


Augmentation du temps retrieval
orion-rag SELECT x100 sur la durée de 5ms à 500ms

Réponse après `make rca`

| Hypothèse | Composant accusé                                                                                         | Ce que mesure sa preuve | Écart par rapport à la valeur normale ?                   | La cause décrit-elle cet écart ? |
| --------- | -------------------------------------------------------------------------------------------------------- | ----------------------- | --------------------------------------------------------- | -------------------------------- |
| 1         | postgres-link Duree requetes gateway par backend et route s'allonge, alors que le serveur distant reste  | cf.1                    | Aucun écart                                               | Non                              |
| 2         | postgres-link Traces lentes POST /ask avec cible postgres:5432, alors que le serveur distant reste rapid | cf.2                    | Multiplication 2 à 3 des temps de traitement des requêtes | Oui                              |

1.
```
histogram_quantile(0.95, sum by (le, backend, route) (rate(gateway_request_duration_seconds_bucket[5m])))
```

2.
```
{ name = "POST /ask" && duration > 2500ms }
```


