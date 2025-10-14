---
title: Conception - Architecture
---

# Architecture du système

## Vue d’ensemble

**Architecture retenue** : Architecture microservices avec API REST

**Description** : 
L'architecture adoptée est une approche microservices modulaire où chaque fonctionnalité principale est découpée en services indépendants mais interopérables. Cette architecture est complétée par une API Gateway qui sert de point d'entrée unique pour le frontend.

**Raisons du choix** :

1. **Évolutivité** : Possibilité de scaler individuellement les services selon la charge
2. **Maintenabilité** : Isolation des fonctionnalités permettant des mises à jour indépendantes
3. **Flexibilité technologique** : Choix des technologies optimales pour chaque service
4. **Résilience** : Défaillance d'un service n'affecte pas l'ensemble du système
5. **Alignement avec l'écosystème UdeM** : Intégration facilitée avec les APIs existantes

## Composants principaux

### Services Backend

**Service Authentification (`auth-service`)**
- Gestion des utilisateurs et rôles
- Intégration CAS Université de Montréal
- Gestion des sessions et tokens JWT
- Contrôle d'accès basé sur les rôles (RBAC)

**Service Cours (`courses-service`)**
- Agrégation des données Planifium
- Gestion du catalogue de cours
- Métadonnées et descriptions des cours
- Relations prérequis/coresquis

**Service Avis (`reviews-service`)**
- Collecte et stockage des évaluations
- Système de modération des avis
- Calcul des statistiques et moyennes
- Détection de patterns et anomalies

**Service Recommandations (`recommendations-service`)**
- Algorithmes de suggestion personnalisée
- Analyse des profils étudiants
- Calcul de compatibilité cours-étudiant
- Moteur de matching intelligent

**Service Analytics (`analytics-service`)**
- Collecte des métriques d'utilisation
- Génération de rapports et statistiques
- Tableaux de bord administrateur
- Tracking des performances système

### Composants Frontend

**Application Web React (`frontend-app`)**
- Interface utilisateur responsive
- Gestion d'état avec Redux
- Routing client-side
- Composants réutilisables

**API Gateway (`api-gateway`)**
- Point d'entrée unique pour toutes les requêtes
- Routage vers les microservices appropriés
- Agrégation de données multiples
- Gestion du cache et rate limiting

### Infrastructure

**Base de données PostgreSQL (`main-db`)**
- Stockage des données structurées
- Relations entre entités
- Transactions ACID

**Cache Redis (`cache-layer`)**
- Sessions utilisateur
- Données fréquemment consultées
- Cache des résultats d'APIs externes

**Message Broker Redis (`message-broker`)**
- Communication asynchrone entre services
- File d'attente pour les tâches background
- Événements système

## Communication entre composants

### Mécanismes d'échange

**HTTP/REST (Synchronne)**
- Appels directs entre frontend et API Gateway
- Communication service à service pour requêtes simples
- Intégration avec APIs externes (Planifium)

**Messages Redis (Asynchrone)**
- Événements de système (nouvel avis, mise à jour cours)
- Tâches background (calculs de recommandations)
- Notifications en temps réel

**WebSocket (Temps réel)**
- Notifications push aux utilisateurs
- Mises à jour en direct des données
- Interface administrateur en temps réel

### Format des données

**JSON (Primary)**
- Requêtes/Réponses API REST
- Stockage de documents dans PostgreSQL (JSONB)
- Messages inter-services
- Configuration des services

**Protobuf (Performance)**
- Communication interne service à service
- Échange de données volumineuses
- Streaming de données analytiques

## Diagramme d'architecture (Modèle C4)

### Niveau 1 - Diagramme de Contexte
![Modele C4](niveau1.png)
### Niveau 2 - Diagramme de Conteneurs
![Modele C4](niveau2.png)
