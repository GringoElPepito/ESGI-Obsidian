# OpenWhisk Bare Metal — kit de déploiement
  
Kit de référence pour un cluster Kubernetes bare-metal avec :
- Cilium (CNI, remplacement de kube-proxy et annonces L2 / LB-IPAM pour les Services LoadBalancer) ;
- Traefik 3 via Helm ;
- cert-manager et une CA interne ;
- provisionnement local via Rancher local-path-provisioner ;
- Apache OpenWhisk via son chart Helm officiel ;
- domaines clients distincts, tous dirigés vers le frontend OpenWhisk.
  
## Valeurs à adapter avant toute installation
  
Les valeurs d'exemple sont fictives :
- LAN : `172.16.0.0/24`
- IP Traefik/Cilium LB-IPAM : `172.16.0.240`
- DNS interne : `172.16.0.254`
- domaine de contrôle : `faas.kube.local`
- clients : `functions.client-a.kube.local`, `functions.client-b.kube.local`
  
Remplace-les dans les manifests et dans `openwhisk/mycluster.yaml`.
  
## Limites et avertissements importants
  
1. **Ce kit est une base de préproduction / validation, pas une certification de production.**
   Le chart OpenWhisk officiel expose des valeurs par défaut anciennes pour plusieurs composants
   (notamment CouchDB, Kafka, ZooKeeper et Redis). Vérifie les versions, CVE, compatibilité
   Kubernetes et politiques de support avant une exposition à des clients.
2. Le chart OpenWhisk officiel déploie plusieurs composants stateful en singleton. Avec du
   stockage local, la perte d'un nœud peut rendre les données indisponibles. `Retain` protège
   contre la suppression accidentelle des PV, mais ne remplace ni réplication ni sauvegardes.
3. Un domaine distinct **n'est pas une frontière d'autorisation**. Les deux domaines de ce kit
   aboutissent au même frontend OpenWhisk. L'authentification et les ACL OpenWhisk restent
   obligatoires. Le Host HTTP ne lie pas automatiquement un domaine à un namespace OpenWhisk.
   Pour imposer « domaine A = tenant A » sans faire confiance au client, il faut une couche
   d'autorisation tenant-aware (middleware/proxy ou service d'onboarding) avant OpenWhisk.
4. Le namespace OpenWhisk est logique. Il ne correspond pas à un namespace Kubernetes et ne
   fournit pas à lui seul une isolation forte des workloads. Pour des clients mutuellement
   non fiables, prévoir une architecture d'exécution renforcée (sandbox/runtime dédié,
   politiques Pod, quotas, réseau, nœuds dédiés et tests d'évasion).
5. Les routes exposent le frontend `owdev-nginx` uniquement. Le frontend OpenWhisk est chargé
   de distribuer les chemins API internes. Ne route pas directement `/api/v1` vers le Controller
   ou `/api` vers l'API Gateway sans reprendre exactement le frontdoor officiel de la version.
6. Le DNS interne doit être accessible par les clients. La CA racine doit être distribuée dans
   leurs magasins de confiance. Les certificats internes ne seront pas approuvés par défaut.
  
## Prérequis
  
- Kubernetes opérationnel ; vérifier `kubectl version` et `kubectl get nodes -o wide`.
- Helm 3.
- Un réseau L2 où les nœuds Cilium peuvent annoncer l'adresse VIP par ARP.
- Un noyau Linux ≥ 5.10 sur les nœuds (requis par Cilium) et aucun autre CNI installé (ou
  une migration planifiée).
- Une adresse IP libre, réservée hors DHCP et hors pool des nœuds.
- Un worker labelisé `openwhisk-role=invoker` (au moins), idéalement plusieurs.
- Accès DNS pour créer les enregistrements A.
- OpenSSL sur la machine d'administration.
  
## Ordre de déploiement
  
### 0. Préparation et inventaire
  
```bash
kubectl get nodes -o wide
kubectl get storageclass
helm version
kubectl version
```
  
Vérifier que le mode réseau autorise le trafic ARP L2 et que le CNI (Cilium, installé à
l'étape 1) permet les communications entre pods. Les exigences OpenWhisk incluent notamment le support des PVC et le hairpin mode
Kubernetes adapté.
  
Labeliser les workers destinés aux Invokers :
  
```bash
kubectl label node <WORKER_1> openwhisk-role=invoker
kubectl label node <WORKER_2> openwhisk-role=invoker
```
  
Ne pas labelliser le control-plane si la politique de l'environnement interdit les workloads dessus.
  
### 1. Cilium (CNI + LoadBalancer L2)
  
Installer Cilium (prendre une version chart compatible avec la version Kubernetes du cluster).
Les annonces L2 exigent le remplacement de kube-proxy (`kubeProxyReplacement=true`) :
  
```bash
helm repo add cilium https://helm.cilium.io/
helm repo update
helm search repo cilium/cilium --versions | head
helm install cilium cilium/cilium -n kube-system \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=172.16.0.100 \
  --set k8sServicePort=6443 \
  --set l2announcements.enabled=true \
  --set externalIPs.enabled=true \
  --set ipam.mode=kubernetes \
  --set cgroup.autoMount.enabled=false \
  --set cgroup.hostRoot=/sys/fs/cgroup \
  --set securityContext.capabilities.ciliumAgent='{CHOWN,KILL,NET_ADMIN,NET_RAW,IPC_LOCK,SYS_ADMIN,SYS_RESOURCE,DAC_OVERRIDE,FOWNER,SETGID,SETUID}' \
  --set securityContext.capabilities.cleanCiliumState='{NET_ADMIN,SYS_ADMIN,SYS_RESOURCE}' \
  --set k8sClientRateLimit.qps=20 \
  --set k8sClientRateLimit.burst=40
kubectl -n kube-system rollout status ds/cilium
kubectl -n kube-system rollout status deploy/cilium-operator
```
  
`ipam.mode=kubernetes` fait utiliser à Cilium les `podCIDR` alloués par Kubernetes à chaque nœud
(`cluster.network.podSubnets`). Sans cela, Cilium prend son pool par défaut `10.0.0.0/8`, hors du
`podSubnets` du cluster. Les `cgroup.*` et `securityContext.*` sont ceux qu'exige Talos.
  
Si le cluster possède déjà un autre CNI ou kube-proxy (cas de Talos par défaut : flannel +
kube-proxy), suivre la section [Migration flannel + kube-proxy vers Cilium](#migration-flannel--kube-proxy-vers-cilium-talos)
(ne pas faire cohabiter deux CNI). Ajuster `k8sClientRateLimit` selon la
taille du cluster : les annonces L2 reposent sur des leases Kubernetes.
  
Créer le pool d'adresses et la politique d'annonce L2 :
  
```bash
kubectl apply -f cilium/lb-pool.yaml
kubectl get ciliumloadbalancerippools
kubectl get ciliuml2announcementpolicies
```
  
Adapter l'adresse `172.16.0.240` à une IP réellement libre, et les `interfaces` de la
politique aux noms réels des cartes réseau des nœuds (`ip -br link`). En mode L2, Cilium
annonce l'adresse via ARP/NDP depuis un nœud élu par lease ; vérifier les VLANs et les règles
réseau. Le nœud annonceur est visible dans `kubectl -n kube-system get lease | grep l2announce`.
  
### 2. Stockage local
  
Installer le provisioner :
  
```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.39/deploy/local-path-storage.yaml
kubectl -n local-path-storage rollout status deploy/local-path-provisioner
```
  
La StorageClass `local-path` est généralement créée par le manifest. Vérifier :
  
```bash
kubectl get storageclass local-path -o yaml
```
  
Pour un premier environnement de validation, marquer la classe comme défaut, attendre le
consommateur et conserver les volumes lors de la suppression des PVC :
  
```bash
kubectl patch storageclass local-path --type merge -p \
'{"reclaimPolicy":"Retain","volumeBindingMode":"WaitForFirstConsumer","metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true","defaultVolumeType":"local"}}}'
```
  
Vérifier la configuration `nodePathMap` du ConfigMap du provisioner et créer le répertoire
de données sur chaque worker (par défaut `/opt/local-path-provisioner`). Le type `local`
implique une affinité de nœud : le pod stateful ne pourra pas simplement redémarrer sur un autre
nœud si son disque est perdu.
  
### 3. Traefik
  
```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm search repo traefik/traefik --versions | head
kubectl create namespace traefik
helm install traefik traefik/traefik -n traefik -f traefik/values.yaml
kubectl -n traefik rollout status deploy/traefik
kubectl -n traefik get svc traefik
```
  
Si le chart ne nomme pas le service `traefik`, vérifier avec `kubectl get svc -n traefik`.
Le service LoadBalancer doit recevoir `172.16.0.240` (via l'annotation
`lbipam.cilium.io/ips` de `traefik/values.yaml`, résolue par Cilium LB-IPAM).
  
### 4. cert-manager et CA interne
  
Installer cert-manager avec une version compatible Kubernetes :
  
```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm search repo jetstack/cert-manager --versions | head
kubectl create namespace cert-manager
helm install cert-manager jetstack/cert-manager -n cert-manager \
  --set crds.enabled=true
kubectl -n cert-manager rollout status deploy/cert-manager
```
  
Créer une CA racine hors du cluster (protéger et sauvegarder la clé privée) :
  
```bash
openssl genrsa -out faas-root-ca.key 4096
openssl req -x509 -new -nodes -key faas-root-ca.key \
  -sha256 -days 3650 \
  -subj "/CN=FaaS Internal Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -out faas-root-ca.crt
  
kubectl -n cert-manager create secret tls faas-internal-ca \
  --cert=faas-root-ca.crt --key=faas-root-ca.key
kubectl apply -f cert-manager/clusterissuer.yaml
```
  
La clé `faas-root-ca.key` ne doit pas être conservée dans Git ni laissée sur un poste non sécurisé.
Distribuer `faas-root-ca.crt` aux clients et postes d'administration via le mécanisme de confiance
de l'entreprise. La CA cert-manager est un composant critique : prévoir rotation et sauvegarde.
  
### 5. DNS interne
  
Créer les enregistrements A suivants dans le DNS interne :
  
```text
faas.kube.local                  A  172.16.0.240
functions.client-a.kube.local    A  172.16.0.240
functions.client-b.kube.local    A  172.16.0.240
```
  
Depuis un poste client :
  
```bash
nslookup functions.client-a.kube.local
```
  
### 6. OpenWhisk
  
Inspecter les valeurs du chart avant installation :
  
```bash
helm repo add openwhisk https://openwhisk.apache.org/charts
helm repo update
helm search repo openwhisk/openwhisk --versions
helm show values openwhisk/openwhisk > openwhisk/upstream-values-reference.yaml
```
  
**Figer la version du chart** après validation, puis installer avec le fichier fourni :
  
```bash
kubectl create namespace openwhisk
helm install owdev openwhisk/openwhisk -n openwhisk \
  -f openwhisk/mycluster.yaml \
  --version <VERSION_CHART_VALIDEE>
```
  
Générer des credentials uniques et remplacer les valeurs `CHANGE_ME_*` dans un fichier de valeurs
protégé, non versionné. `whisk.auth.system` doit rester au format `UUID:secret`.
Ne jamais distribuer l'identité `system` ou `guest` aux clients.
  
Exemple de génération :
  
```bash
SYSTEM_UUID="$(cat /proc/sys/kernel/random/uuid)"
GUEST_UUID="$(cat /proc/sys/kernel/random/uuid)"
SYSTEM_SECRET="$(openssl rand -hex 32)"
GUEST_SECRET="$(openssl rand -hex 32)"
DB_PASSWORD="$(openssl rand -hex 32)"
printf 'whisk.auth.system=%s:%s\n' "$SYSTEM_UUID" "$SYSTEM_SECRET"
printf 'whisk.auth.guest=%s:%s\n' "$GUEST_UUID" "$GUEST_SECRET"
printf 'db.auth.password=%s\n' "$DB_PASSWORD"
```
  
Les clés d'authentification du chart sont des valeurs Helm ; utiliser un fichier protégé par
permissions `0600`, un gestionnaire de secrets ou un mécanisme de secrets Helm adapté. Éviter
les secrets dans l'historique shell et dans Git.
  
Surveiller l'installation :
  
```bash
kubectl get pods -n openwhisk -w
helm status owdev -n openwhisk
kubectl get pvc -n openwhisk
```
  
Le chart indique que le pod `install-packages` doit terminer en `Completed` pour que la
plateforme soit initialisée.
  
### 7. Certificats et domaines (administration et clients)
  
```bash
kubectl apply -f admin/faas.yaml
kubectl apply -f tenants/client-a.yaml
kubectl apply -f tenants/client-b.yaml
kubectl -n openwhisk get certificate
kubectl -n openwhisk get secret admin-tls client-a-tls client-b-tls
```
  
Chaque IngressRoute envoie le domaine vers le frontend unique `owdev-nginx:80`.
Les trois domaines ne créent pas trois plans de contrôle et ne font pas de tenant mapping.
  
#### Route d'administration `faas.kube.local`
  
`admin/faas.yaml` crée un certificat (`admin-tls`) et une IngressRoute (`admin-openwhisk`) pour
le domaine de contrôle `faas.kube.local`. Ce domaine est l'`apiHostName` annoncé par OpenWhisk
dans `openwhisk/mycluster.yaml`. Sans cette route, `faas.kube.local` est résolu vers Traefik mais
reçoit une **404**, et un `wsk` configuré avec ce domaine ne fonctionne pas.
  
Utilité :
- **Administration :** déployer, tester et administrer avec `wsk` sans passer par le domaine d'un
  client, afin de ne pas mélanger les actions d'administration et le trafic client dans les logs.
- **URL de référence :** le chart l'utilise comme API host (URLs des actions web, jobs
  d'installation des packages). Il doit donc être joignable.
- **Séparation :** les identités `system` et `guest` ne doivent jamais être utilisées sur les
  domaines clients. Un domaine distinct permet, si besoin, de le restreindre plus tard au réseau
  d'administration (middleware Traefik `ipAllowList`). Aucune restriction n'est appliquée
  actuellement : comme pour les domaines clients, il n'est **pas** une frontière d'autorisation,
  l'authentification OpenWhisk reste la seule protection.
  
Configuration de `wsk` pour l'administration :
  
```bash
wsk property set --apihost faas.kube.local --auth "<UUID:SECRET>"
wsk -i namespace list   # -i tant que la CA racine n'est pas installée dans le magasin de confiance
```
  
### 8. Validation
  
```bash
kubectl get svc -n traefik
cilium status   # ou : kubectl -n kube-system exec ds/cilium -- cilium-dbg status
kubectl get ciliumloadbalancerippools,ciliuml2announcementpolicies
kubectl get pods -A
kubectl get pvc -n openwhisk
kubectl get ingressroute -n openwhisk
kubectl get certificate -n openwhisk
curl --cacert faas-root-ca.crt -I https://faas.kube.local/
```
  
Tester le TLS et le routage (depuis un client qui fait confiance à la CA) :
  
```bash
curl --cacert faas-root-ca.crt -I https://functions.client-a.kube.local/
curl --cacert faas-root-ca.crt -I https://functions.client-b.kube.local/
```
  
Un `401` ou `404` peut être attendu selon le chemin et la configuration OpenWhisk ; ce test valide
d'abord DNS/TLS/routage, pas encore l'authentification métier.
  
Tester l'API OpenWhisk avec une identité de test limitée :
  
```bash
curl --cacert faas-root-ca.crt -u "$OW_TEST_AUTH" \
  https://functions.client-a.kube.local/api/v1/namespaces
```
  
Créer ensuite une action de test avec `wsk` et l'invoquer. Vérifier qu'un utilisateur du tenant A
ne peut ni lire ni invoquer une action du tenant B.
  
**Test négatif multi-tenant obligatoire :** appeler le domaine A en demandant explicitement le
namespace B avec les credentials A ; la requête doit être refusée. Répéter en sens inverse.
  
### 9. Exploitation et sauvegardes
  
- Sauvegarder CouchDB de façon cohérente, ainsi que les données/configurations critiques.
- Documenter la restauration sur un nœud différent.
- Sauvegarder les PV locaux hors du cluster (NAS/backup target).
- Sauvegarder la CA racine et son secret avec un coffre sécurisé.
- Surveiller PVC, espace disque, Kafka, ZooKeeper, CouchDB, Invokers et événements Kubernetes.
- Tester les redémarrages et la perte d'un worker avant la mise en service client.
- Définir ResourceQuota/LimitRange Kubernetes pour les pods d'exécution si le chart et le modèle
  d'isolation retenus le permettent ; les namespaces OpenWhisk ne sont pas des namespaces K8s.
  
## Migration flannel + kube-proxy vers Cilium (Talos)
  
Talos déploie par défaut **flannel** (CNI) et **kube-proxy**. Cilium avec
`kubeProxyReplacement=true` remplace les deux. Cette section décrit la migration en place d'un
cluster Talos. Elle a une courte interruption par nœud : tous les pods doivent être recréés pour
changer d'IP.
  
### Pourquoi migrer : les symptômes de la cohabitation
  
Installer Cilium à côté de flannel et de kube-proxy donne un état instable. Il se reconnaît à ces
signes :
  
- pods `traefik` ou `controller` redémarrés en boucle (sondes liveness/readiness en timeout) et
  réponses 502 intermittentes ;
- `kubectl get nodes -o wide` affiche en `INTERNAL-IP` une adresse `cilium_host` (ex. `10.0.1.93`)
  au lieu de l'IP réelle du nœud (ex. `172.16.0.100`) ;
- les IP des pods ne sont pas dans `podSubnets` : `10.0.x.x` (pool Cilium par défaut) au lieu de
  `10.244.x.x` ;
- `kube-flannel`, `kube-proxy` et `cilium` tournent tous les trois dans `kube-system` ;
- `flannel.1` apparaît dans les `Direct Routing` de `cilium status`.
  
Diagnostic :
  
```bash
kubectl get nodes -o custom-columns=NOM:.metadata.name,PODCIDR:.spec.podCIDR,IP:.status.addresses[0].address
kubectl get ciliumnodes -o custom-columns=NOM:.metadata.name,IP:.spec.addresses[0].ip,POOL:.spec.ipam.podCIDRs
kubectl -n kube-system get ds                      # kube-flannel / kube-proxy encore présents ?
kubectl -n kube-system get cm cilium-config -o jsonpath='{.data.ipam}{"\n"}'   # cluster-pool = à corriger
export TALOSCONFIG=<chemin>/talosconfig
talosctl -n <IP_NOEUD> get addresses | grep -E "cilium_host|ens33|flannel"
```
  
### Principe
  
Cible : Cilium seul CNI, IPAM = `podCIDR` Kubernetes, `kube-proxy` supprimé, `kubelet` annonçant
l'IP du LAN. Ordre : sauvegarde → Cilium (IPAM) → configuration Talos → recréation des pods nœud
par nœud → suppression de flannel et kube-proxy → redémarrage des nœuds → validation.
  
Les ports VXLAN ne se chevauchent pas (flannel `4789`, Cilium `8472`), donc les deux peuvent
coexister le temps de la migration.
  
Prévoir une fenêtre de maintenance : les composants OpenWhisk stateful sont des singletons avec
PV local, ils sont indisponibles le temps de la recréation de leur pod.
  
### 0. Sauvegardes
  
```bash
export TALOSCONFIG=<chemin>/talosconfig
talosctl -n 172.16.0.100 etcd snapshot etcd-avant-migration.db
  
# Manifests à ré-appliquer en cas de retour arrière
kubectl -n kube-system get ds kube-flannel kube-proxy -o yaml        > backup-flannel-kubeproxy-ds.yaml
kubectl -n kube-system get cm kube-flannel-cfg kube-proxy -o yaml    > backup-flannel-kubeproxy-cm.yaml
helm -n kube-system get values cilium -o yaml                        > backup-cilium-values.yaml
```
  
Ne pas conserver ces fichiers dans Git (ils contiennent la configuration du cluster).
  
### 1. Aligner Cilium sur les podCIDR Kubernetes
  
```bash
helm upgrade cilium cilium/cilium -n kube-system --reuse-values \
  --set ipam.mode=kubernetes
kubectl -n kube-system rollout restart ds/cilium deploy/cilium-operator
kubectl -n kube-system rollout status ds/cilium
kubectl get ciliumnodes -o custom-columns=NOM:.metadata.name,POOL:.spec.ipam.podCIDRs
```
  
Le pool de chaque nœud doit devenir son `podCIDR` (`10.244.x.0/24`). Les pods existants gardent
leur ancienne IP `10.0.x.x` jusqu'à leur recréation (étape 3) : **ne pas continuer** tant que
`cilium status` n'est pas `OK`.
  
### 2. Configuration Talos (kubelet, CNI, kube-proxy)
  
Créer `patch-cilium.yaml` :
  
```yaml
machine:
  kubelet:
    nodeIP:
      validSubnets:
        - 172.16.0.0/24      # LAN des nœuds : empêche kubelet de prendre l'IP de cilium_host
cluster:
  network:
    cni:
      name: none
  proxy:
    disabled: true
```
  
Appliquer nœud par nœud (workers d'abord, control-plane en dernier), en attendant que le nœud
soit `Ready` entre chaque :
  
```bash
for n in 172.16.0.101 172.16.0.102 172.16.0.103 172.16.0.100; do
  talosctl -n $n patch machineconfig --patch cilium/patch-cilium.yaml
  kubectl wait --for=condition=Ready node --all --timeout=300s
done
kubectl get nodes -o wide      # INTERNAL-IP doit être 172.16.0.x
```
  
Ces deux réglages (`cni: none`, `proxy.disabled`) n'empêchent que le **futur** déploiement des
manifests : ils ne suppriment pas flannel ni kube-proxy déjà installés (étape 4). Reporter les
mêmes valeurs dans `controlplane.yaml` et `worker.yaml` pour tout futur nœud.
  
### 3. Recréer les pods nœud par nœud
  
Pour que chaque pod reprenne une IP du `podCIDR` Kubernetes :
  
```bash
for n in worker01 worker02 worker03 master01; do
  kubectl drain $n.kube.local --ignore-daemonsets --delete-emptydir-data --timeout=300s
  kubectl uncordon $n.kube.local
  kubectl get pods -A -o wide --field-selector spec.nodeName=$n.kube.local | grep -v Running
done
```
  
Les pods stateful avec PV `local-path` restent `Pending` jusqu'au `uncordon` de leur nœud ; c'est
attendu. Si le drain est bloqué par un PodDisruptionBudget, attendre le retour d'un réplica sur
un autre nœud plutôt que de forcer.
  
Contrôle : plus aucun pod ne doit avoir une IP `10.0.x.x`.
  
```bash
kubectl get pods -A -o wide | grep -E " 10\.0\."    # doit ne rien afficher (les pods hostNetwork ont l'IP 172.16.0.x)
```
  
### 4. Supprimer flannel et kube-proxy
  
Vérifier d'abord que Cilium assure bien les Services :
  
```bash
kubectl -n kube-system exec ds/cilium -- cilium-dbg status | grep -E "KubeProxyReplacement|Cilium:"
kubectl -n kube-system exec ds/cilium -- cilium-dbg service list | head
```
  
Puis supprimer (les sauvegardes de l'étape 0 permettent de revenir en arrière) :
  
```bash
kubectl -n kube-system delete ds kube-flannel kube-proxy
kubectl -n kube-system delete cm kube-flannel-cfg kube-proxy
kubectl -n kube-system delete sa flannel kube-proxy --ignore-not-found
kubectl delete clusterrole flannel --ignore-not-found
kubectl delete clusterrolebinding flannel kube-proxy --ignore-not-found   # ne pas toucher à system:node-proxier (objet natif)
```
  
### 5. Nettoyer les nœuds
  
Les règles iptables `KUBE-*`, l'interface `flannel.1` et le fichier CNI de flannel restent sur
les nœuds jusqu'à leur redémarrage. Redémarrer un nœud à la fois :
  
```bash
for n in 172.16.0.101 172.16.0.102 172.16.0.103 172.16.0.100; do
  talosctl -n $n reboot --wait --talosconfig ../talosconfig
  kubectl wait --for=condition=Ready node --all --timeout=300s
done
```
  
Contrôle :
  
```bash
talosctl -n 172.16.0.100 get links | grep -E "flannel|cilium"    # plus de flannel.1
talosctl -n 172.16.0.100 ls /etc/cni/net.d                       # 05-cilium.conflist
```
  
### 6. Validation
  
```bash
kubectl get nodes -o wide                    # INTERNAL-IP = 172.16.0.x
kubectl -n kube-system get ds                # cilium et cilium-envoy uniquement
kubectl -n kube-system exec ds/cilium -- cilium-dbg status | grep -E "KubeProxyReplacement|Cilium:|Cluster health"
kubectl get pods -A | grep -vE "Running|Completed"
kubectl -n traefik get pods                   # 2/2 Ready, 0 nouveau redémarrage
kubectl -n traefik get svc traefik           # EXTERNAL-IP 172.16.0.240
curl --ssl-no-revoke --cacert faas-root-ca.crt -I https://faas.kube.local/
```
  
Test pod à pod entre nœuds différents (adapter les noms de nœuds) :
  
```bash
kubectl run net-a --image=busybox:1.36 --overrides='{"spec":{"nodeName":"worker01.kube.local"}}' -- sleep 600
kubectl run net-b --image=busybox:1.36 --overrides='{"spec":{"nodeName":"worker02.kube.local"}}' -- sleep 600
kubectl wait --for=condition=Ready pod/net-a pod/net-b --timeout=120s
kubectl exec net-a -- ping -c 3 $(kubectl get pod net-b -o jsonpath='{.status.podIP}')
kubectl exec net-a -- nslookup kubernetes.default.svc.kube.local
kubectl delete pod net-a net-b
```
  
Puis refaire la validation OpenWhisk de l'étape 8 (route admin, routes clients, invocation d'une
action de test) et vérifier que le job `install-packages` arrive à `Completed`. Pour un contrôle
complet, `cilium connectivity test` peut être lancé (il crée un namespace temporaire).
  
### Retour arrière
  
Avant l'étape 4 : remettre `cni.name`/`proxy.disabled` d'origine dans la configuration Talos et
`ipam.mode=cluster-pool` dans Cilium. Après l'étape 4 : ré-appliquer les sauvegardes de
l'étape 0 (`kubectl apply -f backup-flannel-kubeproxy-*.yaml`), restaurer la configuration Talos,
puis désinstaller Cilium (`helm uninstall cilium -n kube-system`) et redémarrer les nœuds. En cas
de perte de l'API, restaurer le snapshot etcd (`talosctl bootstrap --recover-from=...`).
  
## Désinstallation
  
Ne pas supprimer les PVC/PV avant d'avoir vérifié les sauvegardes. `helm uninstall` ne constitue
pas une procédure de sauvegarde et peut laisser des volumes orphelins selon leur reclaimPolicy.