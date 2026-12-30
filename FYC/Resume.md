# Serverless

Le serverless est un modèle consistant à mettre disposition des clients des ressources qui sont allouées ou désallouées automatiquement en fonction de la charge pesant sur les services du client. Contrairement à ce que pourrait laisser penser le terme en tant que telle, le serverless ne signifie pas qu'il n'y a aucun, bien au contraire. Le serverless signifie surtout qu'il n'y a pas un ou plusieurs serveurs dédiés pour chaque client, les serveurs sont mutualisés et on attribue une portion des ressources disponibles à chaque client en effectuant une mise à l'échelle automatique en temps réel basé sur la quantité de requête à destination des services du client. Le client paye donc les ressources qu'il a consommé et non pour la location d'un serveur dédié dont le prix reste fixe même si celui n'a pas été pleinement exploité, c'est ce qu'on appelle le "pay-as-you-go".

Le serverless présente plusieurs avantages :
- Le développeur (client) n'a plus de responsabilité concernant l'infrastructure, la seule chose dont il doit se soucier est son code. Pour le client, il n'y a donc pas besoin de se charger de concevoir une infrastructure complète, ni de maintenir des systèmes et des dépendances en plus de leur code.
- La facturation est calculé sur les ressources qui ont été réellement consommés par le client.
- La mise à l'échelle automatique, il est possible d'augmenter la quantité de ressources allouées lorsque la charge de travail augmente.

Le serverless peut s'avérer très utile mais n'est clairement pas pertinent pour tous les cas d'usages. Des systèmes se découpant en une multitude de composant peuvent être assez complexe à organiser en serverless.

Le modèle le plus courant du serverless est le FaaS (Function as a Service). C'est le modèle de serverless que nous déploierons au cours des différents travaux pratiques de ce cours.

Une plateforme serverless complète se construit grâce à plusieurs éléments :
- Routage des requêtes, cette étape est assurer par la Gateway. Le but ici est de récupérer les requêtes entrantes, s'assurer que l'utilisateur a les droits nécessaires en l'authentifiant, déterminer la fonction à exécuter et enfin transmettre la requête à l'environnement d'exécution.
- Scheduler (planificateur), c'est lui qui se charge de déterminer sur quel serveur sera exécuté la fonction demandée.
- Autoscaler, lui s'occupe de surveiller la charge du trafic et d'augmenter ou de réduire le nombre d'instance en exécution pour s'adapter au mieux à la quantité de requête. Il est possible de pousser cette notion plus loin avec le "Scale-to-Zero". Traditionnellement, même s'il n'y a aucune requête entrante pour une fonction A, on maintien une instance "tiède" qui est prête à traiter la prochaine requête. Cependant le serverless permet de se passer de cette instance et à la place de déployer en direct une instance lorsqu'il y a une nouvelle requête.
- Environnement d'exécution, c'est un espace isolé, généralement un conteneur, qui va servir à accueillir la fonction et ses dépendances (Runtime, modules etc...) pour pouvoir l'exécuter. Le fournisseur du Fa
- Runtime, c'est le moteur qui va permettre au code de fonctionner, dans le cas d'une fonction python, il est impossible d'exécuter celle-ci si Python n'est pas lui même installé au sein de l'environnement la fonction ne pourra s'exécuter. Le runtime permet de faire le lien entre le code et la plateforme.