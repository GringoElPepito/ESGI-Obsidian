Ce cours traite de la réalisation d'un cloud, mais comment parler de réalisation sans parler de sécurité. À chaque section sera donc liée une rubrique appelée l'instant sécu, qui traite de la sécurisation de l'axe en cours, avec pour objectif d'énumérer les bonnes pratiques, de donner du contexte et de la culture générale, et surtout de traiter les failles et vulnérabilités les plus courantes de chaque partie. Malgré la diversité des technologies, quelques principes reviennent systématiquement et servent de fil conducteur, à savoir la défense en profondeur, le moindre privilège, la séparation et le cloisonnement, la responsabilité partagée, ainsi que la détection et la capacité de reprise. Chaque instant sécu traite d'une couche précise. 

Pour la partie serverless, le but est de comprendre ce qu’implique le changement de paradigme. C’est désormais la responsabilité du fournisseur de sécuriser l’infrastructure, cependant le développeur reste responsable du code qui est produit et exécuté, des permissions accordées ainsi que du cycle de vie des données. L’enjeu pour le développeur se porte désormais plutôt sur la mise en place d’un processus sécurisé de bout en bout plus que la conception d’une architecture système et réseau sécurisée.

Concernant la conteneurisation, le cours se concentre sur le cycle de vie d’un conteneur, de la construction de son image à son déploiement en production. Pour beaucoup la création d’une image de conteneur est une étape anodine. Dans les faits, ce n’est pas du tout le cas, une image construite sans prêter attention aux bonnes pratiques et qui est finalement déployée en environnement de production, peut exposer l’infrastructure à des failles critiques pouvant être exploité par un attaquant qui se fera un malin plaisir de mettre à mal votre infrastructure.

Pour l’orchestration, on aborde 

Au sujet de la virtualisation, nous expliquons l’importance de sécurisé le ou les hyperviseurs ainsi que les machines virtuelles y étant hébergés. Les hyperviseurs sont des éléments centraux pour toutes infrastructures informatiques, si un attaquant parvient à y accéder, alors celui-ci débloque un accès direct à l’intégralité des machines hébergées sur ces mêmes hyperviseurs.

Nous abordons aussi le stockage des données, avec la multiplication des attaques, il n'a jamais été aussi primordiale de stocker ses données en toute sécurité. Tout d'abord il est indispensable de mettre en place de la sauvegarde notamment en respectant la méthode 3-2-1-1-0 qui permet de garantir qu'au moins une copie des données restera hors d'atteinte en cas d'attaque de l'infrastructure. Il faut bien évidemment, complet 

Celui sur le stockage traite de la protection des données, avec le contrôle d'accès, le chiffrement, le cloisonnement par niveau de sensibilité et la sauvegarde. 

Enfin, celui sur la couche physique rappelle que toute la sécurité logicielle repose sur le matériel, avec des équipements à jour, des interfaces protégées et la redondance de l'alimentation et du refroidissement.

