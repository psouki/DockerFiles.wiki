# Analyse d'Impact de l'Infrastructure

## Résumé Exécutif

Cette analyse examine l'architecture actuelle de l'infrastructure et son impact sur les performances du système, la fiabilité et la sécurité. Bien que notre configuration existante ait servi de fondation pour les opérations, l'augmentation des demandes et la complexité de nos applications ont révélé des contraintes architecturales qui nécessitent une attention stratégique. Ce rapport décrit les défis actuels, leur impact métier, et fournit des recommandations pour des améliorations durables dans le cadre des considérations budgétaires.

## Aperçu de l'Architecture Actuelle

Notre infrastructure opère actuellement sur une seule instance EC2 r5 de grande taille hébergeant plusieurs services critiques incluant WordPress, CKAN avec des processus de collecte extensifs, les capacités d'indexation et de recherche Solr, la mise en cache Redis, et des bases de données séparées pour les deux environnements de projet, ainsi que le datastore CKAN. Cette approche consolidée a été initialement implémentée comme une solution économique qui répondait à nos besoins opérationnels immédiats.

## Incidents de Sécurité Récents et Analyse Technique

Les sites ont été victimes d'attaques en production durant les périodes du 11 et du 13, dates qui ont été analysées car c'est à ces moments que les deux sites sont tombés respectivement. L'analyse des logs a révélé une intensité d'attaque considérable avec 4800 requêtes malveillantes enregistrées en seulement 20 minutes, utilisant différents modèles de paramètres à la fin des URL pour contourner les mécanismes de protection.

Les patterns d'attaque identifiés incluent des tentatives d'accès non autorisé aux répertoires wp-content avec des caractères d'échappement malveillants, des requêtes vers des fichiers inexistants comme logo.png dans le cadre probable de reconnaissance système, et des tentatives d'accès aux répertoires d'index avec des paramètres suspects tels que "ldwan=pddmt" suggérant des tentatives d'exploitation de vulnérabilités.

L'événement du 11 en production a révélé des défaillances critiques dans la chaîne de services. Le serveur uwsgi de CKAN n'a plus été capable de traiter le nombre de requêtes reçues, générant l'erreur "uWSGI listen queue of socket '127.0.0.1:8080' (fd:10) full !!! (100/100)". Cette saturation a créé un effet domino sur le serveur nginx de WordPress, qui n'arrivait plus à récupérer les éléments de sa page d'accueil via l'API CKAN. Cette problématique génère des appels curl à chaque chargement de page avec des timeouts après 5 secondes, saturant rapidement le nombre maximum de connexions nginx.

Le serveur Solr a également subi des défaillances critiques, manifestées par l'erreur "OpenJDK 64-Bit Server VM warning: Failed to reserve shared memory. (error = 12)" le 11 en production. Cette défaillance souligne les contraintes de ressources critiques auxquelles fait face le système d'indexation.

## Défis de Performance et Contraintes Architecturales Identifiés

L'analyse post-incident révèle plusieurs contraintes architecturales critiques qui compromettent la stabilité et la performance du système. L'architecture actuelle présente des limitations fondamentales qui créent des vulnérabilités opérationnelles significatives.

La consolidation de l'ensemble des composants logiciels sur une seule machine constitue un défi majeur. WordPress, CKAN, Solr, et Redis opèrent tous sur la même instance, créant une contention des ressources particulièrement problématique lors des pics de charge. Cette configuration monolithique amplifie l'impact des défaillances et complique la résolution des incidents.

Le serveur Solr opère dans des conditions de ressources critiquement insuffisantes, traitant jusqu'à 50 requêtes par seconde avec seulement 512 Mo de RAM allouée. Cette contrainte de ressources devient particulièrement problématique considérant que l'API CKAN permet des requêtes directes dans les jeux de données, créant une charge imprévisible sur le système d'indexation. Cette configuration présente des risques significatifs pour la stabilité et la performance du service.

L'architecture CKAN actuelle ne supporte pas le déploiement en multinœud, empêchant toute possibilité de scaling horizontal. Cette limitation architecturale signifie que l'augmentation de la capacité ne peut se faire que par scaling vertical, approche qui atteint rapidement ses limites techniques et économiques.

La gestion des journaux présente également des défis opérationnels importants. L'absence de centralisation des logs, combinée à la rotation automatique sur les serveurs pour certains composants, empêche la consultation des journaux au-delà de quelques jours. Cette limitation compromet significativement les capacités d'analyse post-incident et de surveillance proactive.

L'analyse du serveur de production révèle la présence d'une base de données inactive qui consomme des ressources inutilement, illustrant le besoin d'optimisation et de nettoyage de l'environnement existant.

## Évaluation de l'Impact Métier

Ces défis techniques se traduisent par des impacts métier mesurables qui affectent notre efficacité opérationnelle et l'expérience utilisateur. Les pannes de service et la dégradation des performances impactent directement la productivité et peuvent affecter notre capacité à fournir des niveaux de service constants aux parties prenantes. Les temps de réponse prolongés et l'indisponibilité du système créent de la frustration pour les utilisateurs et peuvent compromettre la confiance dans nos capacités techniques.

Les incidents de sécurité récents ajoutent une dimension critique à ces impacts. Les interruptions de service causées par les attaques des 11 et 13 ont non seulement affecté la disponibilité mais ont également soulevé des préoccupations légitimes concernant la protection des données et la continuité des services publics. Cette situation compromet notre capacité à maintenir la confiance des citoyens et à respecter nos obligations de service public.

## Analyse des Causes Profondes

Le problème fondamental découle de contraintes de conception architecturale plutôt que de défaillances de composants individuels. L'exécution de plusieurs applications intensives en ressources sur une infrastructure partagée crée des limitations inhérentes qui ne peuvent être entièrement résolues par l'optimisation seule. La conception à point de défaillance unique signifie que les problèmes affectant un service peuvent impacter l'ensemble du système.

La surface d'attaque étendue de l'architecture actuelle expose l'ensemble de l'infrastructure à des risques de sécurité. Les attaques récentes ont démontré que la compromission d'un service peut rapidement se propager à d'autres composants, créant des vulnérabilités en cascade. L'absence d'isolation des services complique également la détection et la mitigation des menaces de sécurité.

## Recommandations Stratégiques Prioritaires

Pour adresser ces défis critiques de manière durable, nous recommandons l'implémentation d'une approche par phases qui traite simultanément les vulnérabilités de sécurité et les contraintes de performance. Cette stratégie nécessite des interventions coordonnées sur plusieurs fronts pour restaurer la stabilité et améliorer la résilience du système.

La séparation immédiate des services critiques constitue la priorité absolue. Le déploiement de CKAN sur des instances dédiées avec une architecture multinœud permettrait non seulement de résoudre les problèmes de saturation uwsgi mais aussi d'implémenter le scaling horizontal nécessaire pour gérer les pics de charge. Cette séparation libérerait également les ressources pour WordPress et améliorerait la stabilité globale du système.

L'optimisation des ressources Solr nécessite une attention immédiate compte tenu de la charge critique de 50 requêtes par seconde avec seulement 512 Mo de RAM. Le déploiement de Solr sur une instance dédiée avec des ressources appropriées améliorerait significativement les performances d'indexation et de recherche. Cette séparation permettrait également d'implémenter des mécanismes de cache plus efficaces pour réduire la charge sur l'API CKAN.

La mise en place d'une architecture de sécurité robuste devient impérative suite aux incidents récents. L'activation de la protection contre les bots dans le WAF réduirait immédiatement la charge de 55% générée par le trafic automatisé. Le repositionnement des sites derrière la zone d'accueil (landing zone architecture) permettrait de bénéficier de la protection Fortigate et d'AWS Shield, créant plusieurs couches de défense contre les attaques futures.

L'implémentation d'une centralisation des journaux améliorerait significativement les capacités de surveillance et d'analyse post-incident. Cette infrastructure permettrait de conserver les logs au-delà de quelques jours et faciliterait la détection proactive des anomalies et des tentatives d'attaque.

La migration vers des instances de base de données dédiées et l'élimination des ressources inutilisées optimiseraient l'utilisation des ressources tout en améliorant les performances. Cette approche permettrait également d'implémenter des stratégies de sauvegarde et de récupération plus robustes.

## Stratégie d'Implémentation Respectueuse du Budget

Comprenant l'importance de la gestion des coûts, nous proposons une approche d'implémentation priorisée qui maximise l'impact tout en respectant les contraintes budgétaires. La phase initiale se concentrerait sur les séparations les plus critiques, telles que l'isolation des services de base de données et des processus de collecte CKAN intensifs en ressources. Cette approche ciblée adresserait les sources principales de problèmes de performance avec un investissement minimal en infrastructure.

L'exploitation des stratégies d'optimisation des coûts AWS, incluant les instances réservées pour les charges de travail prévisibles et les instances spot pour les processus d'arrière-plan non critiques, peut réduire significativement les coûts opérationnels tout en améliorant les performances. De plus, l'implémentation d'autoscaling pour des composants spécifiques nous permet de payer uniquement pour les ressources lorsqu'elles sont nécessaires.

Nous recommandons la conduite d'une analyse coût-bénéfice détaillée pour chaque amélioration proposée, démontrant comment les investissements en infrastructure réduiront les frais généraux opérationnels, minimiseront les coûts d'arrêt, et amélioreront l'efficacité globale. Souvent, le coût de maintien d'une infrastructure problématique dépasse l'investissement requis pour des solutions durables.

## Collaboration et Étapes Suivantes

Progresser nécessite une planification collaborative entre les équipes techniques, les parties prenantes budgétaires, et le personnel opérationnel. Nous proposons d'établir un groupe de travail transfonctionnel pour prioriser les améliorations basées sur l'impact métier et la disponibilité budgétaire. Cette approche assure que les décisions techniques s'alignent avec les priorités métier et les contraintes de ressources.

Les revues d'architecture régulières et les sessions de planification de capacité nous aideront à faire des améliorations incrémentales tout en construisant vers une fondation d'infrastructure plus robuste. En prenant une approche mesurée de la modernisation, nous pouvons adresser les préoccupations immédiates de performance et de sécurité tout en établissant un chemin durable pour la croissance future.

## Conclusion et Recommandation d'Accès à la Zone d'Accueil

Les défis actuels d'infrastructure représentent une opportunité de construire une fondation plus résiliente et évolutive pour nos opérations. Bien que les considérations budgétaires soient importantes, les investissements stratégiques en infrastructure produisent typiquement des retours positifs à travers une fiabilité améliorée, des frais généraux de maintenance réduits, et une efficacité opérationnelle renforcée. Les incidents de sécurité récents soulignent l'urgence de ces améliorations non seulement pour les performances mais aussi pour la protection des services publics.

### Recommandation Prioritaire : Accès à la Zone d'Accueil

Suite à l'analyse approfondie des incidents et des vulnérabilités identifiées, nous recommandons fortement l'approbation de l'accès à la Zone d'Accueil pour nos services critiques. Cette recommandation s'appuie sur une évaluation rigoureuse de la portée, des bénéfices et des risques associés à cette migration.

**Portée de l'Implémentation**

La migration vers la Zone d'Accueil implique le repositionnement de nos services WordPress et CKAN derrière l'architecture de sécurité centralisée du Ministère. Cette migration permettrait l'intégration complète avec les systèmes de protection Fortigate et AWS Shield, créant une architecture de défense en profondeur qui protège nos services contre les menaces externes avant qu'elles n'atteignent les couches applicatives. L'implémentation nécessiterait une coordination avec les équipes de sécurité centrale pour configurer les politiques d'accès appropriées tout en maintenant la fonctionnalité complète des services publics.

**Bénéfices Opérationnels et Sécuritaires**

L'accès à la Zone d'Accueil apporterait des bénéfices immédiats et significatifs à notre posture de sécurité. La protection automatique contre les attaques par déni de service distribué réduirait drastiquement l'impact des incidents similaires à ceux survenus les 11 et 13. La filtration en amont du trafic malveillant diminuerait la charge sur nos serveurs applicatifs, améliorant naturellement les performances et la stabilité des services. Cette protection permettrait également de réduire les 55% de trafic bot actuellement non filtré, libérant des ressources considérables pour les utilisateurs légitimes.

Les capacités de surveillance et d'analyse de la Zone d'Accueil fourniraient une visibilité accrue sur les menaces et les patterns d'attaque, permettant une réponse proactive aux incidents de sécurité. Cette amélioration de la surveillance compléterait parfaitement nos efforts de centralisation des journaux et améliorerait significativement nos capacités d'analyse post-incident.

**Évaluation des Risques et Conséquences**

Le maintien du statu quo présente des risques opérationnels et réputationnels considérables. L'absence de protection en amont expose continuellement nos services aux attaques similaires à celles récemment subies, avec des conséquences potentielles sur la continuité des services publics. Les interruptions de service impactent directement la confiance des citoyens et peuvent compromettre notre capacité à remplir nos obligations de service public.

Les risques financiers associés aux pannes répétées et aux efforts de remédiation post-incident dépassent largement les investissements nécessaires pour une protection appropriée. Les coûts cachés des interruptions de service incluent la perte de productivité, les efforts de récupération, et l'impact sur la réputation institutionnelle.

L'exposition continue aux menaces de sécurité sans protection appropriée présente également des risques de conformité et de gouvernance qui pourraient avoir des implications au-delà de nos services immédiats. La protection des données publiques et la continuité des services constituent des responsabilités fondamentales qui nécessitent une infrastructure de sécurité robuste.

**Conclusion**

L'analyse technique démontre clairement que l'accès à la Zone d'Accueil représente une mesure de protection essentielle qui adresserait immédiatement les vulnérabilités les plus critiques de notre infrastructure. Cette recommandation s'appuie sur des faits techniques concrets et des incidents documentés qui illustrent l'urgence de cette amélioration. Nous sommes engagés à travailler en collaboration avec toutes les parties prenantes pour développer des solutions qui équilibrent l'excellence technique avec la responsabilité fiscale, tout en assurant la protection et la continuité des services publics essentiels.