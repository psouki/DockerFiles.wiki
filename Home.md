Rapport d'analyse de sécurité : ActiveStorage en mode public pour notre déploiement Decidim
Auteur : Pedro Cordeiro, Architecte logiciel
Date : 22 juillet 2025
Objet : Évaluation des risques de sécurité pour l'activation du mode public ActiveStorage
Contexte
En tant qu'architecte logiciel pour notre département, j'ai effectué une analyse complète des implications de sécurité concernant l'activation d'ActiveStorage en mode public pour notre plateforme Decidim.
Statut actuel de notre infrastructure - Situation favorable
J'ai d'abord vérifié notre configuration actuelle et je suis heureux de rapporter que nous sommes déjà sur une base sécurisée :

Ruby 3.3.4 (excellente version, au-delà des exigences)
Decidim 0.29 (version récente avec correctifs de sécurité intégrés)
Rails 7.0.8.1 (inclut les correctifs pour les vulnérabilités critiques)

Vulnérabilités critiques déjà mitigées
Notre version actuelle nous protège contre les vulnérabilités majeures récentes :
✅ CVE-2024-26144 - Fuite d'informations de session dans ActiveStorage (corrigé dans Rails 7.0.8.1)
✅ CVE-2022-21831 - Injection de code potentielle dans ActiveStorage (corrigé dans Rails 7.0.8.1)
Analyse des risques restants
Malgré nos correctifs de sécurité, j'ai identifié plusieurs considérations importantes :
Risques de design inhérents au mode public
1. Modèle d'accès par défaut
Par design, les contrôleurs ActiveStorage sont publiquement accessibles avec des URLs utilisant des signed_id permanents. Toute personne possédant l'URL peut accéder au fichier, contournant notre logique d'authentification application.
2. Sécurité par obscurité
Pour notre contexte de participation civique, ce modèle peut être insuffisant pour des documents contenant des données sensibles des citoyens.
3. Surface d'attaque potentielle
Les endpoints restent exposés et potentiellement vulnérables aux attaques par énumération, même si les URLs sont difficiles à deviner.
Recommandations techniques
Basé sur mon analyse, je propose trois approches :
Option A : Mode public avec surveillance renforcée (Risque acceptable)
Avantages :

Performance optimale pour les fichiers publics
Configuration simple à maintenir
Compatible avec notre infrastructure CDN

Mesures de sécurité requises :

Validation stricte des types de fichiers autorisés
Journalisation détaillée des accès aux blobs
Alertes automatisées sur les patterns d'accès suspects
URLs signées avec expiration courte (configurable)

Option B : Authentification personnalisée (Sécurité maximale)
Implémentation :
ruby# Redéfinition du contrôleur base ActiveStorage
class ActiveStorage::BaseController < ActionController::Base
  before_action :authenticate_user!
  include ActiveStorage::SetCurrent
  protect_from_forgery with: :exception
end
Avantages :

Contrôle d'accès granulaire
Compatibilité avec notre système d'authentification existant
Audit trail complet des accès

Option C : Approche hybride (Recommandée)
Stratégie :

Mode public pour les ressources non-sensibles (images publiques, documents de consultation ouverte)
Authentification personnalisée pour les données sensibles
Classification automatique des fichiers selon leur contexte

Évaluation des risques pour notre contexte
Niveau de risque : MOYEN (mitigé par nos correctifs de sécurité actuels)
Facteurs d'atténuation :

Infrastructure déjà sécurisée (Rails 7.0.8.1)
Équipe technique compétente pour la surveillance
Possibilité d'implémentation progressive

Facteurs de risque :

Nature sensible des données de participation civique
Exigences de confidentialité potentielles
Conformité réglementaire

Ma recommandation finale
En tant qu'architecte logiciel responsable de cette décision, je recommande l'approche hybride (Option C) pour les raisons suivantes :

Sécurité appropriée : Protection des données sensibles tout en maintenant la performance
Flexibilité : Adaptation possible selon l'évolution de nos besoins
Maintenance : Équilibre entre complexité et sécurité
Conformité : Respect des meilleures pratiques pour les données civiques

Ce rapport est basé sur l'analyse des vulnérabilités connues, des meilleures pratiques de sécurité Rails, et de notre contexte spécifique Decidim.