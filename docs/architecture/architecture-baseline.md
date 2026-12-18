# Multivision — Baseline d'architecture

- Version : 0.8
- Statut : baseline normative selon les décisions confirmées du propriétaire
- Date : 2026-12-18
- Référentiel de gouvernance : `project-architecture-governance`
- Dépôt : `Sangwa1304/Multivision`

## 1. Objet et autorité

Multivision est un logiciel de gestion des clients composé d'une application principale Windows et d'une application Android de consultation.

Ce document fixe les décisions et invariants à conserver d'une session de travail à l'autre. Les détails du mécanisme de publication et de synchronisation sont définis dans [google-drive-sync.md](google-drive-sync.md).

**Règle d'autorité : Windows est l'unique autorité d'écriture. Google Drive transporte et stocke les publications de données. Android ne modifie jamais les données métier.**

Les statuts utilisés dans ce document :
- **Confirmé** : décision explicite du propriétaire.
- **Exigence** : comportement obligatoire dérivé d'une décision confirmée.
- **Proposition** : choix technique non encore approuvé.
- **À définir** : information nécessaire avant implémentation.

## 2. Décisions confirmées

| ID | Décision | Statut |
|---|---|---|
| OWN-001 | Un seul ordinateur Windows héberge l'application principale et la base de travail. | Confirmée |
| OWN-002 | Windows détient la base de travail officielle et constitue l'unique autorité d'écriture. | Confirmée |
| OWN-003 | Android est une extension mobile de consultation. | Confirmée |
| OWN-004 | Android est strictement en lecture seule : aucune création, modification ou suppression de données métier depuis Android. Cette décision remplace l'ancienne autorisation d'ajout et de modification des clients sur Android. | Confirmée, remplace l'ancienne OWN-004 |
| OWN-005 | La technologie de développement appartient à l'écosystème .NET. | Confirmée |
| OWN-006 | Android doit pouvoir consulter les données depuis n'importe quel endroit où il dispose d'un accès Internet et peut accéder au compte Google autorisé. La connexion directe Android-Windows n'est plus requise. | Confirmée, remplace l'ancien modèle réseau direct |
| OWN-007 | Google Drive, dans le compte Google du propriétaire/utilisateur autorisé, est explicitement accepté comme stockage de publication et moyen de synchronisation. Aucun autre service cloud, relais hébergé ou backend tiers n'est autorisé sans nouvelle décision. | Confirmée, exception explicite pour Google Drive |
| OWN-008 | Les données et échanges doivent être sécurisés et chiffrés. | Confirmée dans son principe |
| OWN-009 | L'approche VPN privé sans abonnement est abandonnée pour l'architecture actuelle. Aucun VPN n'est requis pour la synchronisation Android. | Décision précédente supersédée |
| OWN-010 | Windows est le seul appareil autorisé à modifier la base de travail et à publier de nouvelles versions de données. | Confirmée |
| OWN-011 | La synchronisation est unidirectionnelle : Windows vers Google Drive vers Android. Aucun changement métier ne remonte d'Android vers Windows. | Confirmée |
| OWN-012 | Android conserve une copie locale de consultation et peut afficher la dernière publication valide lorsque le réseau est indisponible. | Confirmée dans son principe |
| OWN-013 | Le moteur de base de données de travail sur Windows est SQLite. Cette décision ne fixe pas à elle seule le format de publication ni le moteur de stockage local Android. | Confirmée |
| OWN-014 | L'interface de l'application principale Windows sera développée avec WPF, en C# et .NET. | Confirmée |
| OWN-015 | L'application Android sera développée avec .NET MAUI et C#. Elle reste strictement en lecture seule pour les données métier. | Confirmée |
| OWN-016 | Le format des publications destinées à Android est une base SQLite autonome, distincte de la base de travail Windows. La publication ne contient que les données autorisées à la consultation ; la copie locale Android est utilisée en lecture seule. | Confirmée |

## 3. Invariants non négociables

1. Il existe un seul poste Windows maître dans le périmètre actuel.
2. La base de travail Windows est la seule source de vérité modifiable.
3. Android n'obtient aucun droit d'écriture sur la base Windows, sur les publications Drive ou sur les données métier.
4. Google Drive contient des publications destinées à la consultation, pas une base de données active ouverte simultanément par plusieurs appareils.
5. La synchronisation métier est strictement à sens unique : Windows → Google Drive → Android.
6. Android utilise une copie locale distincte pour la consultation. Il ne modifie pas le fichier publié ni sa copie locale.
7. Si Windows n'a pas Internet, il continue à travailler localement. Aucune nouvelle publication distante n'est possible avant le rétablissement de la connexion.
8. Si Android n'a pas Internet, il consulte uniquement sa dernière copie locale validée et indique clairement sa date/version.
9. Une publication incomplète, corrompue, non authentifiée ou dont l'intégrité n'est pas vérifiée ne remplace jamais la copie locale Android valide.
10. Aucun verrou partagé de base de données entre Windows et Android n'est nécessaire ni autorisé dans ce modèle.
11. Aucun accès direct Android au moteur de base de données Windows.
12. Aucun serveur d'application public, VPN, relais tiers ou backend hébergé n'est nécessaire au mécanisme de synchronisation décrit ici.
13. Les opérations d'écriture et le journal d'audit central sont produits sur Windows.
14. Une lecture Android ne doit jamais être présentée comme une modification ou une synchronisation vers la base centrale.

## 4. Responsabilités des composants

### 4.1 Windows — application maître

Windows doit :
- fournir l'interface complète de gestion ;
- héberger et utiliser la base de travail officielle ;
- valider toutes les règles métier et toutes les écritures ;
- enregistrer un journal d'audit structuré pour les opérations importantes ;
- détecter les changements à publier ;
- préparer un instantané cohérent et autonome destiné à Android ;
- chiffrer et publier cet instantané dans le Google Drive autorisé ;
- conserver l'état de la dernière publication réussie ;
- ne jamais considérer un téléversement incomplet comme publié.

### 4.2 Google Drive — stockage de publication

Google Drive doit :
- appartenir au compte Google autorisé par le propriétaire ;
- stocker les publications de consultation et leurs métadonnées de version ;
- permettre à Windows de déposer une nouvelle publication ;
- permettre à Android de lire/télécharger la publication autorisée ;
- ne pas exécuter de logique métier ;
- ne pas être traité comme un moteur SQL, un verrou transactionnel ou un partage de fichier de base actif.

### 4.3 Android — lecteur mobile

Android doit :
- s'authentifier auprès du compte Google autorisé ;
- télécharger les publications disponibles ;
- vérifier leur intégrité et leur authenticité avant activation ;
- maintenir une copie locale de consultation ;
- afficher les données de la dernière publication valide ;
- afficher la date et l'identifiant de la dernière synchronisation réussie ;
- indiquer clairement si les données affichées sont potentiellement anciennes ;
- ne fournir aucune commande de création, modification ou suppression des données métier.

## 5. Flux de publication et de consultation

Le flux normatif est détaillé dans [google-drive-sync.md](google-drive-sync.md). Résumé :
1. L'utilisateur modifie les données dans l'application Windows.
2. Windows valide et enregistre la modification dans la base de travail.
3. Windows prépare une publication cohérente à partir de la base.
4. Windows chiffre et téléverse une nouvelle publication dans Google Drive.
5. Windows met à jour le manifeste de publication uniquement après validation du téléversement.
6. Android lit le manifeste, compare la version avec sa copie locale, puis télécharge la publication si elle est nouvelle.
7. Android vérifie intégrité, version et authenticité, puis remplace sa copie locale de manière contrôlée.
8. Android conserve l'ancienne copie valide si le téléchargement ou la vérification échoue.

## 6. Données, audit et sécurité

### 6.1 Données métier

- La base Windows reste la base de travail et utilise SQLite.
- Le fichier SQLite actif de Windows ne doit jamais être synchronisé directement pendant son utilisation.
- Windows doit produire un instantané cohérent distinct pour la publication.
- Windows produit une base SQLite autonome et distincte de la base de travail, filtrée aux seules données autorisées pour Android.
- Cette base publiée est une copie de consultation, jamais le fichier SQLite actif de Windows.
- Android conserve une copie locale de cette publication et l'ouvre en lecture seule.

### 6.2 Sécurité

Exigences :
- authentification OAuth Google via les mécanismes officiels ;
- accès limité au dossier/fichier Multivision nécessaire, avec les permissions les plus étroites compatibles avec le flux ;
- aucune clé secrète, aucun jeton d'accès ni clé privée dans le dépôt Git ;
- stockage protégé des jetons sur chaque appareil ;
- chiffrement des publications avant leur dépôt dans Drive, en plus du chiffrement du transport ;
- vérification cryptographique de l'intégrité et de l'authenticité avant activation sur Android ;
- révocation possible de l'accès d'un appareil ou d'un compte ;
- aucun secret ou contenu client sensible dans les journaux techniques.

Le chiffrement applicatif est une exigence. L'algorithme, le format de paquet, la génération, le partage, le rotation et la récupération des clés sont **à définir avant implémentation**. Le chiffrement fourni par Google Drive seul ne suffit pas à satisfaire l'exigence de chiffrement applicatif.

### 6.3 Journal d'audit

Le journal d'audit central est écrit par Windows. Il doit comporter, selon le type d'événement :
- identifiant unique ;
- horodatage UTC ;
- utilisateur et poste Windows ;
- action et résultat ;
- identifiant de l'enregistrement concerné ;
- identifiant de corrélation si pertinent.

Les secrets, jetons, clés et copies complètes de données personnelles ne doivent pas apparaître dans les logs. Les règles de conservation et d'accès restent à définir. Le journal d'audit n'est pas modifiable depuis Android.

## 7. Technologies envisagées, non approuvées

| Domaine | Proposition | Statut |
|---|---|---|
| Application Windows | WPF avec C# et .NET | Confirmé par OWN-014 |
| API Windows locale | Non requise pour la synchronisation Drive décrite ici ; peut être réévaluée seulement si un besoin distinct est approuvé | Non retenue actuellement |
| Application Android | .NET MAUI avec C# | Confirmé par OWN-015 |
| Base de travail Windows | SQLite | Confirmé par OWN-013 |
| Publication et copie locale Android | Base SQLite autonome distincte, filtrée et utilisée en lecture seule | Confirmé par OWN-016 |
| Transport cloud | Google Drive API via OAuth | Direction approuvée ; intégration et configuration à concevoir |
| Format de publication | Base SQLite autonome, distincte de la base Windows, filtrée, versionnée et chiffrée | Confirmé par OWN-016 ; détails du paquet à définir |
| Accès aux données | Entity Framework Core | À valider |
| Version .NET | Version LTS compatible avec les plateformes retenues | À déterminer |

Aucun projet, package ou service ne doit être généré sur la seule base des propositions de cette table.

## 8. Périmètre fonctionnel

### Inclus
- gestion complète des données métier sur Windows ;
- publication de données de consultation vers le compte Google Drive autorisé ;
- consultation Android en lecture seule ;
- copie locale Android pour consultation hors ligne ;
- récupération des nouvelles publications ;
- affichage de la version et de la date de fraîcheur des données ;
- chiffrement, contrôle d'intégrité et journal d'audit Windows.

### Exclus
- création, modification ou suppression de données métier depuis Android ;
- synchronisation bidirectionnelle ;
- édition simultanée d'une base partagée ;
- fichier de base actif placé dans un dossier Drive et ouvert par Windows et Android ;
- verrouillage de base par fichier partagé ;
- VPN ou accès réseau direct Android-Windows ;
- service cloud autre que Google Drive explicitement autorisé ;
- serveur relais, backend hébergé ou service tiers supplémentaire ;
- plusieurs postes Windows maîtres.

## 9. Questions restantes avant implémentation

1. Le même compte Google sera-t-il connecté dans les deux applications, ou Windows partagera-t-il un dossier avec un compte Android distinct ?
2. Quel est le modèle de droits Google Drive exact et quel flux OAuth sera utilisé sur Windows et Android ?
3. Comment la clé de chiffrement applicatif sera-t-elle initialisée, protégée, partagée et récupérée ?
4. Quelles tables et quels champs sont autorisés dans la copie Android ?
5. À quelle fréquence Windows publiera-t-il automatiquement les nouvelles versions ?
6. À quelle fréquence Android vérifiera-t-il les nouvelles publications, et l'utilisateur pourra-t-il déclencher une actualisation manuelle ?

Ces questions ne changent pas les invariants déjà confirmés. Elles précisent l'implémentation.

## 10. État de réalisation et de vérification

À la date de cette version :
- la documentation décrit l'architecture cible ;
- aucun code applicatif n'a été généré ou modifié ;
- aucune intégration Google Drive n'a été réalisée ;
- aucun compte Google n'a été connecté ;
- aucun test de synchronisation, chiffrement, hors ligne ou restauration n'a été exécuté ;
- SQLite est confirmé pour la base de travail Windows et pour le format autonome des publications Android ; OAuth, le modèle de données publié et la gestion des clés restent à définir.

Toute session ultérieure doit appliquer les sections 2 et 3 comme décisions normatives, et consulter [google-drive-sync.md](google-drive-sync.md) avant de toucher au mécanisme de données. Une ancienne discussion ou un document supersédé ne peut pas réactiver les capacités d'écriture Android ou le VPN sans décision explicite du propriétaire.
