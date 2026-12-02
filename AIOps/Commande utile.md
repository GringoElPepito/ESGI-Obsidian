# Alloy/Loki

Redémarrer Loki
```bash
docker compose -f compose/docker-compose.yml restart loki
```

Redémarrer Alloy -> (A faire après modification du fichier `config.alloy`) 
```bash
docker compose -f compose/docker-compose.yml restart alloy
```

Vérifier que le nombre de flux maximum Loki n'est pas attein.
Si pas de sortie alors pas de soucis, sinon limite atteinte
```bash
docker compose -f compose/docker-compose.yml logs --since 5m loki | grep 429
```

Clean les flux enregistré par Loki 
```bash
docker compose -f compose/docker-compose.yml rm -sf loki
docker volume rm orion_orion-lokidata
make up
```

Vérifier nombre de flux enregistré par loki
```bash
curl -sG http://127.0.0.1:3000/api/datasources/proxy/uid/loki/loki/api/v1/series --data-urlencode 'match[]={service=~".+"}' | python3 -c 'import json,sys; print(len(json.load(sys.stdin)["data"]))'
```

