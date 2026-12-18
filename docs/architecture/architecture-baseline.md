# Multivision — Baseline d'architecture

- Version : 0.1
- Statut : baseline initiale, à compléter
- Date : 2026-12-18
- Référentiel de gouvernance : `project-architecture-governance`
- Dépôt : `Sangwa1304/Multivision`

## 1. Objet

Multivision est une application de gestion des clients composée d'une application principale Windows et d'une extension Android aux capacités volontairement limitées.

Ce document établit le socle connu du projet. Il sépare les décisions confirmées par le propriétaire des propositions techniques qui nécessitent encore validation. Il ne prétend pas décrire une implémentation existante.

## 2. Décisions confirmées

| ID | Décision | Statut |
|---|---|---|
| OWN-001 | Un seul ordinateur Windows héberge le système central. | Confirmée |
| OWN-002 | Windows héberge la base de données centrale et constitue la source officielle des données. | Confirmée par le besoin initial |
| OWN-003 | Android est une extension mobile, pas une seconde plateforme d'administration complète. | Confirmée |
| OWN-004 | Android peut consulter, ajouter et modifier les fiches clients uniquement. | Confirmée |
| OWN-005 | La technologie de développement appartient à l'écosystème .NET. | Confirmée |
| OWN-006 | Une modification provenant d'Android ne met à jour la base centrale que lorsque le PC Windows est connecté à Internet. | Confirmée |

## 3. Principes fonctionnels et invariants

1. La base centrale réside sur le PC Windows.
2. Windows demeure utilisable lorsque sa connexion Internet est indisponible.
3. Android ne se connecte jamais directement au moteur SQL central.
4. Android n'expose que les fonctions de consultation, création et modification des clients.
5. Une écriture initiée sur Android ne devient officielle qu'après réception, validation et application par le système Windows.
6. Si Windows n'est pas connecté à Internet, les changements mobiles restent en attente et ne sont pas présentés comme enregistrés dans la base centrale.
7. Les suppressions de clients depuis Android sont hors périmètre initial.
8. Les conflits de modification doivent être détectés et signalés. Aucun écrasement silencieux n'est acceptable.
9. L'état de synchronisation et la date de dernière synchronisation doivent être visibles sur Android.

## 4. Architecture logique cible

### 4.1 Système Windows

Responsabilités :
- fournir l'interface principale de gestion ;
- héberger la base de données officielle ;
- appliquer les règles métier et les autorisations ;
- exposer une interface applicative locale aux composants Windows ;
- orchestrer l'échange des opérations mobiles lorsque la connexion Internet est disponible ;
- assurer les sauvegardes et la restauration de la base centrale.

### 4.2 Application Android

Responsabilités :
- consulter les données clients disponibles localement ;
- créer des propositions d'ajout de client ;
- proposer des modifications de fiches clients ;
- conserver localement les changements non encore confirmés par Windows ;
- afficher clairement les opérations en attente, synchronisées ou en conflit.

Limites :
- pas d'accès SQL direct ;
- pas de suppression de client dans la première version ;
- pas de fonctions d'administration réservées à Windows ;
- aucune promesse de mise à jour centrale lorsque Windows est hors ligne.

### 4.3 Synchronisation

Le flux logique attendu est le suivant :

1. Android prépare une opération client et lui attribue un identifiant unique.
2. Android conserve l'opération localement jusqu'à confirmation.
3. L'opération est transmise par HTTPS à un mécanisme de relais accessible sur Internet.
4. Le système Windows, lorsqu'il est connecté, récupère les opérations qui lui sont destinées.
5. Windows authentifie l'origine, vérifie les droits, valide les données et contrôle la version de la fiche concernée.
6. Windows applique l'opération à la base centrale ou la rejette avec un motif explicite.
7. Android reçoit le résultat lors d'un échange ultérieur et met à jour son état local.

Le relais Internet est une proposition de conception, pas encore une décision approuvée. Son hébergement, son coût, la conservation des opérations et le modèle de chiffrement doivent être validés avant toute implémentation.

## 5. Séparation des données et des responsabilités

| Élément | Responsable | Autorité |
|---|---|---|
| Base centrale | Windows | Source officielle |
| Cache de consultation Android | Android | Copie locale non autoritaire |
| File locale des opérations en attente | Android | Opérations non encore appliquées |
| Relais de synchronisation proposé | Service externe | Transport temporaire, sans autorité métier |
| Validation métier des opérations mobiles | Windows | Décision finale |

Le relais ne doit pas devenir une seconde base métier ni décider lui-même de la validité d'une modification client.

## 6. Technologies envisagées, non encore approuvées

Les choix suivants sont des propositions techniques compatibles avec la préférence .NET. Ils ne sont pas considérés comme des décisions du propriétaire tant qu'ils ne sont pas explicitement confirmés.

| Domaine | Proposition | Statut |
|---|---|---|
| Application Windows | WPF avec C# | À valider |
| API Windows | ASP.NET Core Web API | À valider |
| Service de synchronisation Windows | .NET Worker Service | À valider |
| Application Android | .NET MAUI avec C# | À valider |
| Cache Android | SQLite | À valider |
| Base centrale | SQL Server (édition à déterminer) | À valider |
| Accès aux données | Entity Framework Core | À valider |
| Version du runtime | Version .NET LTS compatible avec les outils de déploiement retenus | À déterminer |
| Relais Internet | Service HTTPS avec file persistante d'opérations | À valider |

Aucun projet applicatif ni dépendance ne doit être généré sur la seule base de ces propositions.

## 7. Sécurité et intégrité attendues

- Chiffrement des communications réseau avec HTTPS.
- Authentification des appareils et contrôle des autorisations.
- Stockage protégé des secrets sur Android.
- Validation côté Windows de toutes les données reçues.
- Identifiant d'opération unique et traitement idempotent afin d'éviter les doublons lors des reprises.
- Contrôle de version des fiches clients pour détecter les modifications concurrentes.
- Journalisation des résultats de synchronisation sans exposer les secrets.
- Sauvegarde régulière de la base centrale et vérification périodique de la restauration.

Les mécanismes précis d'identité, de chiffrement de bout en bout et de gestion des appareils restent à concevoir et à valider.

## 8. Questions d'architecture qui bloquent l'implémentation

Ces sujets ont un impact direct sur les composants, les coûts ou les comportements. Ils ne doivent pas être tranchés implicitement.

1. **Relais Internet :** le propriétaire accepte-t-il un service hébergé externe, potentiellement payant, qui conserve temporairement les opérations mobiles ?
2. **Consultation Android hors ligne :** Android peut-il consulter le dernier cache local même lorsque le PC Windows est éteint ou sans Internet ?
3. **Technologies concrètes :** WPF pour Windows, .NET MAUI pour Android et SQL Server pour la base centrale sont-ils acceptés ?
4. **Données client :** quels champs constituent une fiche client et lesquels sont obligatoires ? Cette définition est nécessaire avant de fixer les contrats API et le schéma de données.

## 9. Périmètre de la première version

Inclus :
- gestion des clients sur Windows ;
- consultation des clients sur Android ;
- ajout et modification des clients sur Android ;
- stockage local des opérations mobiles en attente ;
- synchronisation conditionnée par la disponibilité Internet de Windows ;
- détection des conflits et retour d'état à Android ;
- sauvegarde et restauration de la base centrale.

Exclus de la première version :
- suppression de clients depuis Android ;
- administration complète depuis Android ;
- accès direct d'Android à SQL Server ;
- synchronisation centrale lorsque Windows est hors ligne ;
- synchronisation entre plusieurs PC Windows.

## 10. Séquence de réalisation proposée

1. Valider les choix d'infrastructure et les questions bloquantes.
2. Définir le modèle client, les règles métier et les contrats de données.
3. Construire le socle Windows et la persistance centrale.
4. Construire l'API et les tests de contrat.
5. Mettre en place le transport et le service de synchronisation.
6. Construire l'application Android et son stockage local.
7. Tester les scénarios en ligne, hors ligne, de reprise et de conflit.
8. Préparer l'installation, les sauvegardes, la restauration et la documentation d'exploitation.

## 11. État de l'implémentation et vérification

À la création de cette baseline :
- le dépôt ne contenait aucun fichier ni aucune branche ;
- aucun code applicatif n'a été inspecté ;
- aucun projet .NET n'a été généré ;
- aucun test ni build n'a été exécuté.

Les prochaines modifications devront être limitées aux décisions confirmées et aux choix techniques explicitement validés. Toute proposition nouvelle restera identifiée comme telle jusqu'à approbation du propriétaire.
