---
title: Analyse des besoins - Cas d'utilisation
---

# Cas d'utilisation

## Vue d’ensemble

Le système de plateforme d'aide au choix de cours permet aux étudiants de l'Université de Montréal de prendre des décisions éclairées concernant leur sélection de cours. Cette analyse présente les cas d'utilisation principaux qui décrivent les interactions entre les acteurs et le système.

## Liste des cas d'utilisation

| ID | Nom | Acteurs principaux | Description |
|----|-----|---------------------|-------------|
| CU01 | Consulter les informations d'un cours | Étudiant, Utilisateur invité | Consultation des détails et statistiques d'un cours spécifique |
| CU02 | Comparer plusieurs cours | Étudiant authentifié | Comparaison côte à côte de différents cours |
| CU03 | Donner son avis sur un cours | Étudiant authentifié | Soumission d'une évaluation et de commentaires sur un cours suivi |
| CU04 | Personnaliser le profil étudiant | Étudiant authentifié | Configuration des préférences et du profil académique |
| CU05 | Recevoir des recommandations | Étudiant authentifié | Obtention de suggestions personnalisées de cours |
| CU06 | Gérer les données des cours | Administrateur | Administration et mise à jour des informations des cours |
| CU07 | Modérer les avis étudiants | Administrateur | Validation et modération des évaluations soumises |
| CU08 | Générer des rapports d'utilisation | Administrateur | Production de statistiques et analyses d'utilisation |

## Détail

### CU01 - Consulter les informations d'un cours

**Acteurs** : Étudiant (principal), Utilisateur invité (secondaire)  
**Préconditions** : Le cours existe dans la base de données  
**Postconditions** : L'utilisateur a accès aux informations détaillées du cours  
**Déclencheur** : L'utilisateur recherche ou sélectionne un cours spécifique  
**Dépendances** : Accès aux données Planifium et aux statistiques académiques  
**But** : Fournir une vue complète et transparente des caractéristiques d'un cours pour faciliter la prise de décision  

### CU02 - Comparer plusieurs cours

**Acteurs** : Étudiant authentifié (principal)  
**Préconditions** : L'utilisateur est authentifié, au moins deux cours sont sélectionnés  
**Postconditions** : Affichage comparatif des cours sélectionnés  
**Déclencheur** : L'utilisateur demande une comparaison entre plusieurs cours  
**Dépendances** : Données disponibles pour tous les cours sélectionnés  
**But** : Permettre une analyse comparative objective entre différents cours basée sur des critères multiples  

### CU03 - Donner son avis sur un cours

**Acteurs** : Étudiant authentifié (principal)  
**Préconditions** : L'étudiant est authentifié et a suivi le cours évalué  
**Postconditions** : L'avis est enregistré et disponible après modération  
**Déclencheur** : L'étudiant souhaite partager son expérience sur un cours  
**Dépendances** : Vérification de l'inscription passée au cours  
**But** : Enrichir la base de connaissances avec des retours d'expérience authentiques  

### CU04 - Personnaliser le profil étudiant

**Acteurs** : Étudiant authentifié (principal)  
**Préconditions** : L'utilisateur possède un compte et est connecté  
**Postconditions** : Les préférences sont sauvegardées et utilisées pour les recommandations  
**Déclencheur** : L'étudiant accède à ses paramètres de profil  
**Dépendances** : Système d'authentification fonctionnel  
**But** : Adapter l'expérience utilisateur et les recommandations au profil individuel  

### CU05 - Recevoir des recommandations

**Acteurs** : Étudiant authentifié (principal)  
**Préconditions** : Profil étudiant complété avec informations académiques  
**Postconditions** : Liste personnalisée de suggestions de cours affichée  
**Déclencheur** : Consultation de la page d'accueil ou demande explicite  
**Dépendances** : Algorithmes de recommandation, données de profil à jour  
**But** : Proposer des choix de cours optimisés selon le parcours et les objectifs académiques  

### CU06 - Gérer les données des cours

**Acteurs** : Administrateur (principal)  
**Préconditions** : Accès administrateur validé  
**Postconditions** : Base de données des cours mise à jour  
**Déclencheur** : Changements dans l'offre de cours ou corrections nécessaires  
**Dépendances** : Synchronisation avec les sources de données officielles  
**But** : Maintenir l'exactitude et la fraîcheur des informations des cours  

### CU07 - Modérer les avis étudiants

**Acteurs** : Administrateur (principal)  
**Préconditions** : Nouveaux avis en attente de modération  
**Postconditions** : Avis validés ou rejetés selon les règles établies  
**Déclencheur** : Soumission d'un nouvel avis par un étudiant  
**Dépendances** : Politique de modération définie  
**But** : Assurer la qualité et la pertinence des évaluations partagées  

### CU08 - Générer des rapports d'utilisation

**Acteurs** : Administrateur (principal)  
**Préconditions** : Données d'utilisation collectées sur une période  
**Postconditions** : Rapports statistiques produits et accessibles  
**Déclencheur** : Demande d'analyse ou période de reporting  
**Dépendances** : Infrastructure de collecte de données opérationnelle  
**But** : Fournir des insights sur l'utilisation de la plateforme et son impact

![Diagramme des Cas D'utilisation](CU.png)
