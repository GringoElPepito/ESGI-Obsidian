# Serverless

Le serverless est un modèle consistant à mettre disposition des clients des ressources qui sont allouées ou désallouées automatiquement en fonction de la charge pesant sur les services du client. Contrairement à ce que pourrait laisser penser le terme en tant que telle, le serverless ne signifie pas qu'il n'y a aucun, bien au contraire. Le serverless signifie surtout qu'il n'y a pas un ou plusieurs serveurs dédiés pour chaque client, les serveurs sont mutualisés et on attribue une portion des ressources disponibles à chaque client en effectuant une mise à l'échelle automatique en temps réel basé sur la quantité de requête à destination des services du client. Le client paye donc les ressources qu'il a consommé et non pour la location d'un serveur dédié dont le prix reste fixe même si celui n'a pas été pleinement exploité, c'est ce qu'on appelle le "pay-as-you-go".

Le serverless présente plusieurs avantages :
- Le développeur (client) n'a plus de responsabilité concernant l'infrastructure, la seule chose dont il doit se soucier est son code. Pour le client, il n'y a donc pas besoin de se charger de concevoir une infrastructure complète, ni de maintenir des systèmes et des dépendances en plus de leur code.
- La facturation est calculé sur les ressources qui ont été réellement consommés par le client.
- La mise à l'échelle automatique, il est possible d'augmenter la quantité de ressources allouées lorsque la charge de travail augmente.

Le serverless peut s'avérer très utile mais n'est clairement pas pertinent pour tous les cas d'usages. Des systèmes se découpant en une multitude de composant peuvent être assez complexe à organiser en serverless.

Le modèle le plus courant du serverless est le FaaS (Function as a Service). C'est le modèle de serverless que nous déploierons au cours des différents travaux pratiques de ce cours.

Le serverless se construit sur plusieurs composants