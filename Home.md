Contexte
Notre infrastructure, initialement conçue comme solution économique consolidée, fait face à des défis croissants liés à l'évolution des besoins et l'augmentation du trafic. Les incidents des 11 et 13 (4800 requêtes en 20 minutes) ont mis en lumière des contraintes architecturales qui affectent la performance et la stabilité des services publics.
Situation Actuelle
Architecture consolidée actuelle :

Tous les services (WordPress, CKAN, Solr, Redis, bases de données) sur une instance unique
Solr traite 50 requêtes/seconde avec 512Mo RAM
55% du trafic généré par des bots non filtrés
Services non protégés par la Zone d'Accueil (Fortigate/AWS Shield)

Impact observé :

Contention des ressources lors des pics d'utilisation
Timeouts quand WordPress accède à l'API CKAN (effet domino)
Saturation uwsgi : "listen queue full !!! (100/100)"
Erreurs mémoire Solr : "Failed to reserve shared memory"

Défis Techniques Identifiés
L'architecture monolithique crée des interdépendances où les problèmes d'un service affectent l'ensemble du système. Durant les incidents, la saturation du serveur uwsgi de CKAN a empêché WordPress de récupérer les éléments de sa page d'accueil, créant des appels curl avec timeouts de 5 secondes qui ont rapidement saturé nginx.
Ces contraintes architecturales rendent difficile la garantie de performances stables, particulièrement lors des pics d'utilisation ou face aux attaques automatisées. L'absence de scaling horizontal empêche l'adaptation aux variations de charge.
Conséquences Prévisibles
Sans amélioration architecturale :

Récurrence des problèmes de performance lors des pics d'utilisation
Vulnérabilité continue aux attaques similaires aux incidents récents
Dégradation progressive avec l'augmentation naturelle du trafic
Difficultés croissantes à maintenir la qualité de service

Solution Immédiate Recommandée
Accès à la Zone d'Accueil du Ministère
Bénéfices immédiats :

Filtration de 55% du trafic bot qui surcharge actuellement le système
Protection Fortigate et AWS Shield contre les attaques externes
Amélioration des performances par réduction de la charge serveur
Stabilisation des services publics

Impact attendu :

Réduction significative de la charge sur l'infrastructure existante
Protection contre les patterns d'attaque qui ont causé les incidents récents
Amélioration de la réactivité des services pour les utilisateurs légitimes

Modernisation à Long Terme
La Zone d'Accueil constitue une première étape critique. Une modernisation complète nécessiterait la séparation des services et l'implémentation du scaling horizontal pour assurer une croissance durable.
Recommandation
L'approbation de l'accès à la Zone d'Accueil représente une amélioration immédiate et nécessaire qui adresserait les contraintes les plus pressantes tout en respectant les considérations budgétaires. Cette solution permettrait de stabiliser les services publics en attendant une évolution architecturale plus complète.

Analyse basée sur l'évaluation technique des incidents des 11 et 13 et l'audit de l'infrastructure actuelle.