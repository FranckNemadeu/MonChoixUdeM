---
title: Conception - Présentation générale
---

# Conception

Cette section présente les grandes lignes de l'architecture et des choix de conception retenus pour la plateforme d'aide au choix de cours.

## Approche utilisée

### Architecture choisie : Microservices avec API Gateway

**Pattern architectural** : Architecture microservices modulaire avec séparation des responsabilités

**Justification du choix** :
- **Évolutivité différentielle** : Possibilité de scaler individuellement les services selon la charge (ex: service de recommandations plus sollicité)
- **Indépendance technologique** : Flexibilité dans le choix des technologies pour chaque service
- **Résilience** : Isolation des pannes - un service défaillant n'affecte pas l'ensemble de la plateforme
- **Maintenabilité** : Équipes pouvant travailler simultanément sur différents services
- **Alignement métier** : Découpage naturel selon les domaines fonctionnels identifiés

### Découpage en modules

**Couche Présentation** :
- **Frontend React** : Interface utilisateur responsive avec architecture composants
- **API Gateway** : Point d'entrée unique, routage, agrégation, cache

**Couche Métier (Microservices)** :
- **Service Authentification** : Gestion identités, CAS UdeM, sécurité
- **Service Cours** : Catalogue, données Planifium, métadonnées
- **Service Avis** : Collecte évaluations, modération, statistiques
- **Service Recommandations** : Algorithmes personnalisation, moteur de matching
- **Service Analytics** : Métriques, rapports, tableaux de bord

**Couche Données** :
- **PostgreSQL** : Données structurées, relations, transactions
- **Redis** : Cache sessions, données fréquentes, message broker
- **Stockage fichiers** : Documents, images, exports

**Couche Infrastructure** :
- **Docker & Orchestration** : Isolation, déploiement, scaling
- **Monitoring** : Logs, métriques, alertes
- **CI/CD** : Intégration, tests, déploiement automatique

## Contraintes prises en compte

### Contraintes techniques

**Hébergement et Infrastructure** :
- **Environnement UdeM** : Intégration avec l'infrastructure existante de l'université
- **Compatibilité CAS** : Authentification via le système centralisé de l'université
- **API Planifium** : Contraintes de rate limiting et format de données imposés
- **Performance** : Temps de réponse < 2s malgré l'agrégation de multiples sources

**Stack technologique** :
- **Python/Django** : Choisi pour sa maturité, sécurité et écosystème éducatif
- **PostgreSQL** : Requirements ACID pour les données académiques critiques
- **React/TypeScript** : Interface moderne avec typage statique pour la robustesse
- **Redis** : Nécessité de cache distribué pour les pics d'utilisation

### Contraintes imposées par les exigences

**Sécurité et Confidentialité** :
- **RGPD/PIPEDA** : Anonymisation stricte des données personnelles
- **Authentification CAS** : Obligation d'utiliser le système universitaire
- **Audit trail** : Traçabilité complète des actions administrateur
- **Chiffrement** : Données sensibles chiffrées en transit et au repos

**Performance et Disponibilité** :
- **Pics saisonniers** : Architecture scalable pour les périodes d'inscription
- **Temps réel** : Mises à jour immédiates des disponibilités de cours
- **Cache stratégique** : Réduction de la charge sur les APIs externes
- **Fallback** : Mécanismes de dégradation gracieuse en cas d'indisponibilité

**Intégration et Interopérabilité** :
- **Standards REST** : API conforme aux normes industry pour l'intégration future
- **Format données** : JSON standardisé pour l'échange avec les systèmes UdeM
- **Documentation** : API documentée avec OpenAPI/Swagger
- **Webhooks** : Support pour les notifications asynchrones vers autres systèmes

**Expérience Utilisateur** :
- **Accessibilité** : Conformité WCAG 2.1 AA pour tous les profils étudiants
- **Responsive** : Support mobile/tablette/desktop natif
- **Performance perçue** : Loading states, skeleton screens, optimisations
- **Internationalisation** : Support bilingue français/anglais

### Contraintes organisationnelles

**Calendrier académique** :
- **Périodes critiques** : Disponibilité garantie pendant les inscriptions
- **Maintenance** : Fenêtres alignées sur les vacances académiques
- **Mises à jour** : Synchronisation avec le calendrier universitaire

**Formation et support** :
- **Documentation** : Guides utilisateur adaptés aux différents profils étudiants
- **Support** : Intégration avec les services d'aide existants de l'université
- **Formation** : Sessions dédiées pour les conseillers pédagogiques
