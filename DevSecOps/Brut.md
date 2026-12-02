GitOps -> gestion de l'infrastructure via un git.

ArgoCD permet de synchroniser une infra en se basant sur un dépôt Git.
NE PAS ROLLBACK AVEC ARGOCD -> Rollback depuis serveur Git.

Trois manière de déployer un ensemble de Pods :
- Deployment -> déploiement d'instances Stateless
- DaemonSet
- StatefulSet

Il existe aussi les ReplicaSet qui permettent de définir combien de 

Pre-hooks lançant un script avant le push d'un commit pour détecter les fuites de mots de passe avec gitleaks.

Utilisation d'un coffre-fort centralisé OpenBao, HashiCorp Vault.

On teste une sous-branche