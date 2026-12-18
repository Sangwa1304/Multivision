# Multivision — Baseline d'architecture

- Version : 0.4
- Statut : baseline mise à jour selon les décisions du propriétaire
- Date : 2026-12-18
- Référentiel de gouvernance : `project-architecture-governance`
- Dépôt : `Sangwa1304/Multivision`

## 1. Objet

Multivision est une application de gestion des clients composée d'une application principale Windows et d'une extension Android aux capacités volontairement limitées.

Ce document sépare les décisions confirmées par le propriétaire des propositions techniques qui nécessitent encore validation. Il ne prétend pas décrire une implémentation existante.

## 2. Décisions confirmées

| ID | Décision | Statut |
|---|---|---|
| OWN-001 | Un seul ordinateur Windows héberge le système central. | Confirmée |
| OWN-002 | Windows héberge la base de données centrale et constitue la source officielle des données. | Confirmée |
| OWN-003 | Android est une extension mobile, pas une seconde plateforme d'administration complète. | Confirmée |
| OWN-004 | Android peut consulter, ajouter et modifier les fiches clients uniquement. | Confirmée |
| OWN-005 | La technologie de développement appartient à l'écosystème .NET. | Confirmée |
| OWN-006 | La communication Android-Windows doit être possible depuis n'importe quel endroit. | Confirmée |
| OWN-007 | Aucun service cloud, relais hébergé ou service tiers en ligne n'est autorisé pour le fonctionnement de Multivision. | Confirmée |
| OWN-008 | Les échanges et les données doivent bénéficier d'une sécurité stricte et d'un chiffrement adapté. | Confirmée dans son principe |\n| OWN-009 | Le VPN privé est accepté à condition qu'il ne nécessite aucun abonnement payant. | Confirmée |

## 3. Principes fonctionnels et invariants

1. La base centrale réside sur le PC Windows.
2. Windows demeure la seule source officielle des données.
3. Android ne se connecte jamais directement au moteur SQL central.
4. Android n'expose que les fonctions de consultation, création et modification des clients.
5. Une écriture initiée sur Android ne devient officielle qu'après réception, validation et application par le système Windows.
6. Si Windows est éteint ou inaccessible, les changements mobiles restent en attente sur Android et ne sont pas présentés comme enregistrés dans la base centrale.
7. Les suppressions de clients depuis Android sont hors périmètre initial.
8. Les conflits de modification doivent être détectés et signalés. Aucun écrasement silencieux n'est acceptable.
9. L'état de synchronisation et la date de dernière synchronisation doivent être visibles sur Android.
10. Aucun service cloud ou relais tiers ne doit être requis pour transporter, stocker ou traiter les données de Multivision.

## 4. Architecture logique cible

### 4.1 Système Windows

Responsabilités :
- fournir l'interface principale de gestion ;
- héberger la base de données officielle ;
- appliquer les règles métier et les autorisations ;
- exposer une API sécurisée pour les connexions Android autorisées ;
- accepter et traiter les opérations mobiles ;
- assurer les sauvegardes, la restauration et les journaux d'audit.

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
- aucune promesse de mise à jour centrale lorsque Windows est inaccessible.

### 4.3 Communication distante directe

La communication doit fonctionner depuis n'importe quel endroit, sans service cloud ni relais tiers. Le modèle logique est donc une communication entre l'application Android et l'API hébergée sur le PC Windows, à travers un chemin réseau privé et sécurisé.

Le propriétaire a approuvé le principe d'un VPN privé, à la condition qu'il ne nécessite aucun abonnement. La solution devra être auto-contrôlée, sans fournisseur VPN payant, relais cloud ni service tiers hébergeant les données. WireGuard est une option technique privilégiée à évaluer, car son logiciel est libre et ne requiert pas d'abonnement. Son adoption définitive dépendra toutefois de la faisabilité réseau (adresse IP publique, éventuel CGNAT de l'opérateur, configuration du routeur et disponibilité du PC). Aucun coût nul ne peut être garanti avant ces vérifications : un éventuel service ou changement facturé par le fournisseur d'accès serait distinct du VPN. Le dossier de faisabilité et de déploiement est détaillé dans [network-access.md](network-access.md).

Flux logique :
1. Android prépare une opération client et lui attribue un identifiant unique.
2. Android conserve l'opération localement jusqu'à confirmation.
3. Lorsque le PC Windows est joignable via le canal privé, Android établit une connexion authentifiée et chiffrée vers l'API Windows.
4. Windows vérifie l'identité de l'appareil, ses droits, les données reçues et la version de la fiche concernée.
5. Windows applique l'opération à la base centrale ou la rejette avec un motif explicite.
6. Windows inscrit le résultat dans le journal d'audit.
7. Android reçoit le résultat et met à jour son état local.

Si Windows est hors ligne, éteint ou non joignable, aucune synchronisation centrale n'est possible. Les opérations restent en attente sur Android.

## 5. Séparation des données et des responsabilités

| Élément | Responsable | Autorité |
|---|---|---|
| Base centrale | Windows | Source officielle |
| API applicative | Windows | Point d'entrée sécurisé |
| Cache de consultation Android | Android | Copie locale non autoritaire |
| File locale des opérations en attente | Android | Opérations non encore appliquées |
| Canal réseau privé distant | VPN auto-contrôlé sans abonnement, technologie à confirmer | Transport uniquement |
| Validation métier des opérations mobiles | Windows | Décision finale |
| Journal d'audit central | Windows | Historique de référence |

Aucun composant de transport ne doit devenir une seconde base métier ni décider lui-même de la validité d'une modification client.

## 6. Technologies envisagées, non encore approuvées

Les choix suivants sont des propositions techniques compatibles avec la préférence .NET. Ils ne sont pas considérés comme des décisions du propriétaire tant qu'ils ne sont pas explicitement confirmés.

| Domaine | Proposition | Statut |
|---|---|---|
| Application Windows | WPF avec C# | À valider |
| API Windows | ASP.NET Core Web API | À valider |
| Application Android | .NET MAUI avec C# | À valider |
| Cache Android | SQLite | À valider |
| Base centrale | SQL Server (édition à déterminer) | À valider |
| Accès aux données | Entity Framework Core | À valider |
| Version du runtime | Version .NET LTS compatible avec les outils de déploiement retenus | À déterminer |
| Accès distant privé | VPN auto-contrôlé sans abonnement, WireGuard candidat | Principe approuvé ; faisabilité et choix technique à vérifier |

Aucun projet applicatif ni dépendance ne doit être généré sur la seule base de ces propositions.

## 7. Sécurité, chiffrement et traçabilité

Les exigences de sécurité confirmées dans leur principe sont :
- communications réseau chiffrées et authentifiées ;
- authentification individuelle des appareils Android autorisés ;
- contrôle des autorisations côté Windows pour chaque opération ;
- stockage protégé des secrets et clés sur Android et Windows ;
- validation côté Windows de toutes les données reçues ;
- identifiant unique d'opération et traitement idempotent afin d'éviter les doublons lors des reprises ;
- contrôle de version des fiches clients pour détecter les modifications concurrentes ;
- sauvegarde régulière de la base centrale et vérification périodique de la restauration.

### 7.1 Journal d'audit

Le besoin de traçabilité est retenu comme exigence. Chaque opération importante doit produire un événement d'audit structuré, avec des champs cohérents et exploitables, notamment :
- identifiant unique de l'événement ;
- date et heure enregistrées par Windows, avec fuseau ou référence UTC ;
- identifiant de l'utilisateur et de l'appareil, selon le modèle d'identité retenu ;
- type d'action (consultation sensible, création, modification, authentification, rejet, synchronisation, administration) ;
- identifiant de la fiche client concernée, sans recopier inutilement ses données personnelles dans les journaux ;
- résultat de l'opération et motif de rejet, le cas échéant ;
- identifiant de corrélation permettant de relier une opération Android à son traitement Windows.

Les journaux doivent être protégés contre l'altération non autorisée, accessibles uniquement aux rôles autorisés, sauvegardés et conservés selon une durée à définir. Les mots de passe, jetons, clés privées et données sensibles complètes ne doivent jamais être écrits dans les logs.

La formulation « lignes propres » est interprétée ici comme des entrées de journal d'audit structurées. Le format technique, la durée de conservation, les règles d'accès et l'éventuelle exportation des journaux restent à définir.

## 8. Questions d'architecture qui bloquent l'implémentation

1. **Faisabilité réseau :** le fournisseur d'accès Internet du PC Windows fournit-il une adresse IP publique joignable, ou utilise-t-il un CGNAT qui empêcherait une connexion VPN entrante directe ?\n2. **VPN :** vérifier la possibilité de déployer WireGuard sans abonnement, avec la configuration du routeur ou une solution réseau alternative ne nécessitant pas de service tiers payant.
3. **Consultation Android hors ligne :** Android peut-il consulter le dernier cache local même lorsque le PC Windows est éteint ou inaccessible ?
4. **Technologies concrètes :** WPF pour Windows, .NET MAUI pour Android et SQL Server pour la base centrale sont-ils acceptés ?
5. **Données client :** quels champs constituent une fiche client et lesquels sont obligatoires ?
6. **Traçabilité :** quelle durée de conservation des journaux est requise et quels rôles pourront les consulter ou les exporter ?

## 9. Périmètre de la première version

Inclus :
- gestion des clients sur Windows ;
- consultation des clients sur Android ;
- ajout et modification des clients sur Android ;
- stockage local des opérations mobiles en attente ;
- communication distante directe et sécurisée lorsque Windows est joignable ;
- détection des conflits et retour d'état à Android ;
- journal d'audit structuré ;
- sauvegarde et restauration de la base centrale.

Exclus de la première version :
- suppression de clients depuis Android ;
- administration complète depuis Android ;
- accès direct d'Android à SQL Server ;
- synchronisation centrale lorsque Windows est hors ligne ou inaccessible ;
- synchronisation entre plusieurs PC Windows ;
- service cloud, relais hébergé ou stockage tiers des données.

## 10. Séquence de réalisation proposée

1. Vérifier la connectivité distante et la faisabilité d'un VPN auto-contrôlé sans abonnement.\n2. Valider les choix techniques bloquants.
3. Définir le modèle client, les règles métier et les contrats de données.
4. Définir le modèle d'identité des utilisateurs et des appareils, les règles de chiffrement et le journal d'audit.
5. Construire le socle Windows et la persistance centrale.
6. Construire l'API et les tests de contrat et de sécurité.
7. Mettre en place la communication distante privée.
8. Construire l'application Android et son stockage local.
9. Tester les scénarios en ligne, hors ligne, de reprise, de conflit et de sécurité.
10. Préparer l'installation, les sauvegardes, la restauration et la documentation d'exploitation.

## 11. État de l'implémentation et vérification

À la mise à jour de cette baseline :
- le dépôt contenait uniquement la documentation d'architecture créée précédemment ;
- aucun code applicatif n'a été généré ;
- aucun test ni build n'a été exécuté ;
- le relais Internet tiers initialement envisagé est écarté conformément à la décision OWN-007 ;
- le principe du VPN privé sans abonnement est approuvé (OWN-009) ; le choix WireGuard et la faisabilité réseau restent à vérifier.

Les prochaines modifications devront rester limitées aux décisions confirmées et aux choix techniques explicitement validés. Toute proposition nouvelle restera identifiée comme telle jusqu'à approbation du propriétaire.
