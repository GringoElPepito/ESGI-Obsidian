Contexte d'entreprise Nordel -> modèle IA interne Orion basé sur Qwen3.5.

Game Day éviter IA agentic.

Toute affirmation cite la requête, son résultat et l'horodatage.

Orion plateforme servant à faire du RAG et de la réponse au question.

Les quatres signaux d'observabilité :
- Métriques -> (Charge CPU, Temps de réponse)
- Logs -> évènements textuels 
- Traces -> Parcours distribué d'une requête à travers chaque microservice. 
- Profils -> Echantillonnage de pile. Consommation CPU et mémoire par fonction


Culture DevOps -> automatiser le maximum de choses
Culture SRI -> 
- La méthode USE sonde les ressources matérielles : 
	- utilisation : % de capacité active
	- saturation : travail en file d'attente
	- erreurs : rejets ou échecs matériels pour HTTP erreur 4XX & 5XX sauf 429.
- La méthode RED :
	- Rate -> requêtes par seconde
	- Errors -> échecs HTTP 5XX
	- Duration -> centiles p50 et P95
	- Golden Signals (Google) : RED + saturation

Prometheus - Grafana

Ollama -> PC
LLMd
vLLM -> GPU
Tensor-RT -> Nvidia


Checks :
- Nagios, Zabbix : Sondes binaire sur seuil fixe, sans corrélation

Séries :
- Prometheus : Modèle pull dimensionnel à labels et requêtes PromQL -> stack kubernetes/conteneur

Standard :
- OpenTelemetry : standard pour les métriques, traces, et logs. SDK et collecteur neutres pour traces, métriques et logs.
Plateformes :
- Datadog, Dynatrace : SaaS, tout-en-un à corrélation intégrée et coût à l'usage
- Splunk : spécialisé sécu


CheckMK -> alternative à Zabbix.

SLO 

Check de la quantité de requête sur un intervalle idéalement suffisamment long.
P95 -> 95% du trafic est égale ou inférieur

budget error est la quantité d'erreur tolérer sur l'infra.
On continue les déploiements tant que le budget n'est pas atteint.
Lorsque celui-ci est atteint on stoppe tous les déploiements et on travail sur la résilience de l'infra.

Burn rate -> vitesse à laquelle le budget error est consommé

ne pas se contenter d'un code HTTP 200 OK.

Loki/Alloy pour les logs sur Kubernetes.
Loki -> config/loki/loki.yaml

Loki par défaut plafond à 1000 flux (1 flux = 1 étiquettes) donc faire attention à l'utilisation des labels (éviter de créer trop de labels différents).

Pour le Game Day, potentiellement :
- Potentiellement beaucoup de requête en statut 429 car mauvaise configuration

RGPD :
- Effacer toutes les données personnelles avant l'enregistrement des logs
- Ne conserver le logs que le temps nécessaires au traitement -> Loki garde par défaut les logs pendant 24h

Observabilité :
- Métriques
- Logs
- Traces -> une trace suit une requête en bout en bout ; chaque étape est un span

corriger les requête dans l'archive