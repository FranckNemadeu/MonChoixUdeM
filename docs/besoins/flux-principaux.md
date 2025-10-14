![Diagramme d'activité](activite.jpeg)
## Description des flux complexes

### Flux 1 : Consultation et comparaison de cours

**Objectif** : Permettre à l'étudiant d'explorer et de comparer efficacement différents cours

**Séquences principales** :
1. **Accès initial** : L'étudiant arrive sur la plateforme (authentifié ou non)
2. **Recherche** : Utilisation des filtres (domaine, niveau, professeur, etc.)
3. **Consultation individuelle** : Affichage du tableau de bord du cours avec :
   - Informations officielles (Planifium)
   - Statistiques historiques (taux de réussite, charge travail)
   - Avis étudiants (moyennes, commentaires)
4. **Comparaison** : Sélection multiple pour vue comparative côte à côte
5. **Analyse** : Visualisation des différences sur critères clés

**Points de décision** :
- Choix des critères de comparaison
- Nombre maximum de cours comparables simultanément
- Profondeur des détails affichés

### Flux 2 : Soumission et modération d'avis

**Objectif** : Assurer une collecte d'avis de qualité tout en maintenant l'intégrité des données

**Séquences principales** :
1. **Vérification d'éligibilité** : Confirmation que l'étudiant a suivi le cours
2. **Collecte structurée** : Formulaire standardisé avec échelles normalisées
3. **Modération automatique** : Détection des patterns suspects (spam, extrêmes)
4. **Modération manuelle** : Validation humaine pour cas ambigus
5. **Feedback** : Notification à l'étudiant du statut de son avis

**Règles de modération** :
- Avis rejeté si langage inapproprié
- Suspicion de faux avis (même IP, patterns similaires)
- Avis extrêmes nécessitent validation supplémentaire

### Flux 3 : Génération de recommandations personnalisées

**Objectif** : Fournir des suggestions pertinentes basées sur le profil individuel

**Séquences principales** :
1. **Analyse du profil** : Parcours académique, notes, préférences déclarées
2. **Apprentissage des patterns** : Identification des cours similaires appréciés
3. **Calcul de compatibilité** : Score basé sur multiples facteurs
4. **Filtrage contextuel** : Respect des contraintes du programme
5. **Explication des recommandations** : Justification transparente des suggestions

**Facteurs considérés** :
- Performance académique dans domaines similaires
- Intérêts exprimés via les recherches et consultations
- Contraintes de parcours (prérequis, séquencement)
- Retours d'étudiants au profil comparable

### Flux 4 : Processus complet de choix de cours

**Objectif** : Accompagner l'étudiant dans l'ensemble du processus décisionnel

**Séquences principales** :
1. **Définition des objectifs** : Clarification des priorités académiques
2. **Exploration guidée** : Suggestions basées sur les objectifs
3. **Évaluation approfondie** : Analyse détaillée des options prometteuses
4. **Validation des contraintes** : Vérification de la faisabilité
5. **Finalisation** : Préparation pour l'inscription officielle

**Intégrations** :
- Export vers Planifium pour inscription
- Génération d'emploi du temps prévisionnel
- Alertes pour conflits potentiels

