Pré-requis :
- ISO TALOS
- talosctl (outil cli)
- kubectl (outil cli)
- helm (outil cli)

# Etape 1
Installer 4 VM Talos :
- master01
	- CPU : 2
	- RAM : 2Gb
	- Disk : 20Gb
	- Network : Bridge
- worker01
	- CPU : 2
	- RAM : 2Gb
	- Disk : 20Gb
	- Network : Bridge
- worker02
	- CPU : 2
	- RAM : 2Gb
	- Disk : 20Gb
	- Network : Bridge
- worker03
	- CPU : 2
	- RAM : 2Gb
	- Disk : 20Gb
	- Network : Bridge

Configurer le réseau des instances Talos 

# Etape 2 - Déploiement du cluster Kubernetes
Dans le shell de votre machine d'administration taper les commandes suivantes :
```bash
# Variable contenant l'IP du node Master
export MASTER_IP=172.16.0.100 
# Variable contenant les IP des nodes Worker
export WORKER_IP=("172.16.0.101","172.16.0.102","172.16.0.103") 

# Récupération des disques
talosctl get disks --insecure --nodes $MASTER_IP 

# Génération des fichiers de configurtion
talosctl gen config fyc --dns-domain kube.local --install-disk /dev/sda https://$MASTER_IP:6443 --additional-sans $MASTER_IP,master01.kube.local 

# Appliquer la configuration généré sur le master pour la première fois
talosctl apply-config --insecure --nodes $MASTER_IP --file controlplane.yaml

# Appliquer la configuration généré sur les workers pour la première fois
talosctl apply-config --insecure --nodes $WORKER_IP --file worker.yaml

# Initialisation de ETCD et démarrage des composants du control-plane
talosctl bootstrap --nodes $MASTER_IP --endpoints $MASTER_IP --talosconfig talosconfig

# Récupération de la configuration kubectl
talosctl kubeconfig --nodes $MASTER_IP --talosconfig talosconfig
```

# Etape 3 - Configuration de l'Ingress

Ajout du dépôt helm Traefik et création du namespace :
```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update

kubectl create namespace traefik
```

Création du fichier `traefik-values.yaml` pour la configuration de Traefik:
```YAML
deployment:
  replicas: 2

providers:
  kubernetesCRD:
    enabled: true
    allowCrossNamespace: false

  kubernetesIngress:
    enabled: true

service:
  type: LoadBalancer

ports:
  web:
    port: 8000
    exposedPort: 80
    redirections:
      entryPoint:
        to: websecure
        scheme: https
        permanent: true

  websecure:
    port: 8443
    exposedPort: 443

ingressRoute:
  dashboard:
    enabled: false

logs:
  general:
    level: INFO

  access:
    enabled: true
```

Installation de Traefik :
```bash
helm install traefik traefik/traefik \
  --namespace traefik \
  -f traefik-values.yaml
```

# Etape ? - Configuration du stockage
Il faut dans un premier temps modifier la configuration machine Talos pour y ajouter un stockage local, vous pouvez :
- Soit utiliser cette commande `talosctl -n $WORKER_IP edit machineconfig --talosconfig talosconfig`, puis ajouter la configuration `patch-storage.yaml`.
- Soit vous créer un fichier contenant la configuration `patch-storage.yaml` puis lancer cette commande `talosctl -n $WORKER_IP patch machineconfig --patch @patch-storage.yaml --talosconfig talosconfig`

`patch-storage.yaml`
```YAML
# patch-storage.yaml
machine:
  kubelet:
    extraMounts:
      - destination: /var/local-path-provisioner
        type: bind
        source: /var/local-path-provisioner
        options: [bind, rshared, rw]
```

Une fois fait exécuter les commandes suivantes :
```bash
# Application des configuration pour la création d'un stockage local
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml

# 
kubectl label ns local-path-storage pod-security.kubernetes.io/enforce=privileged

# 
kubectl patch sc local-path -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

# 
kubectl create namespace openwhisk

# 
kubectl label namespace openwhisk pod-security.kubernetes.io/enforce=privileged

# Labelisation des worker
kubectl label nodes worker01.kube.local worker02.kube.local worker03.kube.local openwhisk-role=invoker

# Labelisation du Master
kubectl label nodes master01.kube.local openwhisk-role=core
```

