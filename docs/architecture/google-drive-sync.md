# Multivision — Architecture détaillée de publication et synchronisation Google Drive

- Version : 1.3
- Statut : spécification d'architecture basée sur les décisions confirmées du propriétaire ; détails techniques identifiés comme à définir
- Date : 2026-12-18
- Document normatif associé : [architecture-baseline.md](architecture-baseline.md)
- Dépôt : `Sangwa1304/Multivision`

## 1. Objet et règle de lecture

Ce document décrit le comportement attendu de la base de données, de Windows, de Google Drive et d'Android. Il doit être lu comme la référence de continuité pour toute analyse ou implémentation ultérieure.

**RÈGLE ABSOLUE : WINDOWS ÉCRIT. ANDROID LIT. GOOGLE DRIVE STOCKE ET DISTRIBUE DES PUBLICATIONS.**

Aucune session de travail ne doit réinterpréter ces rôles sans une nouvelle décision explicite du propriétaire.

Les termes :
- **DOIT / NE DOIT PAS** indiquent une exigence normative.
- **DEVRAIT** indique une recommandation d'architecture.
- **À DÉFINIR** signale un choix technique qui n'a pas encore été approuvé.
- **HORS PÉRIMÈTRE** indique une capacité interdite dans la version actuelle.

## 2. Décisions propriétaires applicables

- L'application Windows utilisera WPF avec C# et .NET.

- Un seul PC Windows est le poste maître.
- La base de travail officielle est hébergée et modifiée sur Windows.
- Android est une application strictement en lecture seule.
- Google Drive du compte Google autorisé est accepté comme stockage de publication et moyen de synchronisation.
- La synchronisation métier est à sens unique : Windows → Google Drive → Android.
- Android peut consulter sa dernière copie locale valide sans connexion Internet.
- Les données et échanges doivent être sécurisés et chiffrés.
- Aucun VPN, serveur relais, backend cloud propre à Multivision ou autre service cloud tiers n'est requis ni autorisé par cette décision.
- SQLite est confirmé pour la base de travail Windows.
- WPF avec C# et .NET est confirmé pour l'application Windows.
- .NET MAUI avec C# est confirmé pour l'application Android.
- OWN-016 : les publications Android sont des bases SQLite autonomes distinctes de la base de travail Windows, filtrées aux données autorisées et utilisées en lecture seule sur Android.
- La gestion des clés reste à définir.

Cette décision remplace les anciennes règles autorisant Android à ajouter ou modifier des clients, ainsi que l'ancien scénario de connexion directe Android-Windows par VPN.

## 3. Modèle conceptuel

Il existe trois espaces de données distincts. Ils ne doivent jamais être confondus.

### 3.1 Base de travail Windows

- Moteur confirmé : SQLite.
- Emplacement logique : stockage local du PC Windows.
- Propriétaire fonctionnel : application Windows.
- Autorité : source officielle et seule source modifiable.
- Lecture/écriture : Windows uniquement.
- Android n'accède jamais directement à cette base.
- Google Drive ne synchronise jamais le fichier actif de cette base comme un fichier de travail partagé.

### 3.2 Publication distante Google Drive

- Emplacement logique : dossier Multivision dédié dans le compte Google autorisé.
- Contenu : bases SQLite autonomes de consultation, filtrées aux données autorisées, versionnées, accompagnées d'un manifeste et des métadonnées nécessaires.
- Chaque base publiée est distincte de la base SQLite active de Windows et ne constitue jamais un fichier de travail partagé.
- Écriture : application Windows uniquement.
- Lecture : applications Windows et Android selon leurs besoins.
- Android ne modifie, ne renomme, ne supprime et ne remplace aucune publication.
- Google Drive n'exécute aucune règle métier et ne constitue pas un moteur de base de données.

### 3.3 Copie locale Android

- Emplacement : stockage privé de l'application Android.
- Contenu : copie locale de la base SQLite autonome publiée, téléchargée, déchiffrée et validée pour consultation.
- Autorité : copie non autoritaire, dérivée de Windows.
- Accès : base ouverte en lecture seule ; aucune écriture métier n'est autorisée.
- Android peut remplacer cette copie uniquement par une publication plus récente, entièrement reçue et vérifiée.
- Android ne téléverse aucune modification métier.

## 4. Diagramme du flux

```mermaid
flowchart TD
    W[Application Windows] -->|lecture / écriture| DB[(Base de travail Windows)]
    DB -->|instantané cohérent| P[Préparation de publication]
    P -->|chiffrement + version| G[(Google Drive)]
    G -->|manifeste + publication| A[Application Android]
    A -->|validation + activation| C[(Copie locale Android)]
    C -->|lecture seule| U[Utilisateur Android]
```

Il n'existe aucune flèche de modification d'Android vers Windows ou Google Drive. Le retour technique de statut OAuth ou de téléchargement n'est pas une écriture métier.

## 5. Règles d'écriture Windows

1. Toute création, modification ou suppression métier est initiée dans Windows.
2. Windows valide les règles métier.
3. Windows enregistre la transaction dans la base de travail locale.
4. Une écriture métier réussie reste réussie même si Google Drive est momentanément indisponible.
5. L'indisponibilité de Drive ne doit pas annuler une transaction locale déjà validée.
6. Windows marque la publication distante comme en retard / en attente lorsque la base locale est plus récente que la dernière publication réussie.
7. Windows ne doit jamais déclarer une version publiée avant que le téléversement et les contrôles de publication aient réussi.
8. Le journal d'audit est écrit localement par Windows selon les règles du projet. Il peut être inclus dans une publication uniquement si une décision ultérieure définit explicitement quelles informations sont consultables sur Android.

## 6. Construction d'une publication

Une publication est un instantané cohérent et autonome des données autorisées à la consultation mobile. Ce n'est pas le fichier actif de la base Windows.

Le processus doit suivre cet ordre logique :

1. Identifier la version logique des données source.
2. Créer un instantané cohérent à un point de transaction défini.
3. Extraire uniquement les tables, colonnes et relations autorisées pour Android.
4. Produire une base SQLite autonome distincte de la base de travail Windows, contenant uniquement les tables, colonnes et relations autorisées pour Android.
5. Ajouter les métadonnées de version et de schéma.
6. Calculer une empreinte cryptographique du contenu.
7. Chiffrer le paquet avant transfert vers Google Drive.
8. Téléverser le paquet sous un identifiant/nom de publication unique et immuable.
9. Vérifier que le fichier téléversé est complet et correspond aux métadonnées attendues.
10. Mettre à jour le manifeste pour désigner cette publication comme version courante.
11. Marquer Windows comme synchronisé uniquement après réussite de la publication complète.

### 6.1 Publication versionnée

Chaque publication DOIT être immuable après publication. Une nouvelle publication crée une nouvelle version ; elle ne réécrit pas le contenu d'une version déjà publiée.

Le manifeste désigne la dernière publication validée et contient au minimum :
- identifiant de publication unique ;
- numéro de version monotone pour cette base ;
- version du schéma de publication ;
- date/heure UTC de génération ;
- identifiant de la version source Windows ;
- identifiant Drive du paquet ;
- taille attendue ;
- empreinte cryptographique ;
- informations nécessaires à la validation d'authenticité ;
- statut de publication.

Le format exact du manifeste et la stratégie de conservation des anciennes versions sont À DÉFINIR.

### 6.2 Manifeste et ordre de publication

Le manifeste ne doit pointer vers une publication qu'après téléversement et vérification du paquet. Android lit d'abord le manifeste, puis télécharge le paquet référencé.

Comme Windows est le seul producteur, il n'y a pas de compétition normale entre plusieurs écrivains. Le mécanisme doit néanmoins détecter un état incomplet ou incohérent et le signaler plutôt que de supposer une publication valide.

## 7. Synchronisation Android

Au démarrage, à une fréquence périodique À DÉFINIR et à la demande de l'utilisateur :

1. Android vérifie l'accès au compte Google autorisé.
2. Android lit les métadonnées du manifeste.
3. Android compare le numéro de version avec celui de sa copie locale active.
4. Si aucune version plus récente n'est disponible, Android conserve sa copie.
5. Si une version plus récente est disponible, Android télécharge le paquet dans un emplacement temporaire privé.
6. Android vérifie taille, empreinte, authenticité, version et compatibilité de schéma.
7. Android déchiffre le paquet après validation des éléments nécessaires.
8. Android vérifie que la base ou le jeu de données local est lisible et complet.
9. Android active la nouvelle copie par un remplacement contrôlé, sans exposer un état partiellement téléchargé.
10. Android conserve l'ancienne copie jusqu'à confirmation de l'activation réussie.
11. Android affiche la nouvelle version et son horodatage de publication.

Si une étape échoue, Android abandonne la nouvelle copie temporaire, conserve la dernière copie valide et affiche une erreur de synchronisation compréhensible.

## 8. États visibles dans les applications

### 8.1 Windows

Windows doit distinguer au minimum :
- **À jour** : la dernière version locale a été publiée et confirmée sur Drive.
- **Publication en attente** : des données locales ont changé depuis la dernière publication.
- **Publication en cours** : le paquet est en préparation ou téléversement.
- **Échec de publication** : la publication a échoué ; la base locale reste la référence.
- **Compte Google déconnecté / autorisation expirée** : publication impossible jusqu'à réauthentification.
- **Dernière publication** : version et horodatage du dernier succès confirmé.

### 8.2 Android

Android doit distinguer au minimum :
- **À jour** : la copie locale correspond à la dernière publication connue.
- **Nouvelle version disponible** : une publication plus récente est détectée mais pas encore activée.
- **Téléchargement en cours**.
- **Vérification en cours**.
- **Hors ligne** : la copie locale est consultable, mais sa fraîcheur n'est pas vérifiable.
- **Synchronisation échouée** : la copie locale précédente reste active.
- **Dernière mise à jour** : date, heure et numéro de version de la copie locale active.

Android ne doit jamais afficher « données à jour » s'il n'a pas pu vérifier la dernière publication disponible.

## 9. Comportement hors ligne et reprise

### 9.1 Windows hors ligne

- Windows continue à lire et écrire dans sa base locale.
- Aucune publication Google Drive ne peut être considérée comme réussie sans accès à Drive.
- L'état de publication reste en attente.
- À la reconnexion, Windows prépare une publication représentant l'état local courant.
- Les changements locaux successifs peuvent être regroupés dans un instantané plus récent ; la publication n'a pas besoin d'envoyer chaque transaction individuellement.

### 9.2 Android hors ligne

- Android ouvre la dernière copie locale validée.
- Android ne tente aucune modification métier.
- Android indique la date et la version des données consultées.
- Android ne peut pas savoir si Windows a publié une version plus récente depuis sa dernière connexion.
- Au retour du réseau, Android relit le manifeste avant de déclarer sa copie à jour.

### 9.3 Interruption pendant un transfert

- Un paquet partiellement téléchargé ou téléversé n'est jamais activé.
- Une reprise de transfert peut être envisagée selon les capacités de l'API Drive et de l'implémentation, mais elle ne doit jamais compromettre l'intégrité.
- Les fichiers temporaires doivent être nettoyés selon une politique sûre.
- Le manifeste ne doit jamais être avancé sur un simple début de transfert.

## 10. Gestion des versions et compatibilité

Chaque publication doit porter une version de données et une version de schéma distinctes.

- Une version de données identifie le contenu publié.
- Une version de schéma identifie la structure attendue par l'application Android.
- Android doit refuser une publication dont le schéma est incompatible.
- Une mise à jour Android ne doit pas détruire sa copie locale précédente avant d'avoir validé la nouvelle.
- Une restauration Windows doit produire une nouvelle version de publication ; elle ne doit pas réutiliser un numéro de version antérieur.
- Les anciennes publications peuvent être conservées pour reprise, mais la durée et la politique de rétention sont À DÉFINIR.

## 11. Authentification Google Drive et autorisations

- Les applications utilisent les flux OAuth officiels adaptés à leur plateforme.
- Le compte Google utilisé doit être celui autorisé par le propriétaire pour les données Multivision.
- Windows a besoin des droits nécessaires pour créer et mettre à jour les publications et le manifeste dans le dossier dédié.
- Android a besoin uniquement des droits de lecture nécessaires sur les publications.
- Android ne reçoit pas de droit de suppression ni de modification des fichiers de publication.
- Les jetons d'accès et de renouvellement sont stockés dans les stockages sécurisés des plateformes.
- Les identifiants OAuth, secrets client, jetons et clés ne sont jamais commis dans Git.
- Le comportement lorsque le compte Google change, est révoqué ou perd l'accès doit être traité comme une erreur d'autorisation, jamais comme une base vide.

Les scopes OAuth précis, le type d'application OAuth, la méthode de partage du dossier et le comportement de connexion sur plusieurs appareils sont À DÉFINIR. Aucun service backend intermédiaire ne doit être ajouté pour faciliter OAuth.

## 12. Chiffrement et intégrité

L'exigence du propriétaire est que les données et les échanges soient sécurisés et chiffrés.

Exigences obligatoires :
- HTTPS/TLS pour les communications avec Google ;
- chiffrement applicatif du paquet avant dépôt dans Drive ;
- authentification cryptographique de la publication ;
- vérification d'intégrité avant activation Android ;
- stockage protégé des clés et jetons ;
- aucune clé privée ou donnée secrète dans les logs ou le dépôt.

Le chiffrement du transport et le chiffrement au repos fournis par le fournisseur ne remplacent pas le chiffrement applicatif exigé.

À DÉFINIR avant code :
- algorithme et mode de chiffrement authentifié ;
- format de l'enveloppe chiffrée ;
- création initiale de la clé ;
- manière sûre de rendre la clé disponible sur les deux appareils autorisés ;
- rotation, révocation et récupération après perte d'appareil ;
- éventuel chiffrement séparé des métadonnées.

Ne pas inventer une clé commune codée en dur, ne pas intégrer une clé dans l'application et ne pas envoyer la clé en clair par e-mail, QR code ou fichier Drive.

## 13. Confidentialité et filtrage des données

La publication Android ne doit contenir que les données nécessaires à la consultation mobile et explicitement autorisées.

- Les tables/champs publiés sont À DÉFINIR.
- Les données sensibles non nécessaires doivent être exclues.
- Les journaux d'audit complets restent sur Windows par défaut.
- Les pièces jointes et documents clients ne sont pas inclus implicitement ; leur publication nécessiterait une décision spécifique.
- Les identifiants internes et relations doivent rester cohérents dans l'instantané.
- Le format publié ne doit pas permettre à Android de réécrire la source Windows.

## 14. Gestion des erreurs

| Situation | Comportement obligatoire |
|---|---|
| Internet absent sur Windows | Continuer le travail local ; marquer la publication en attente |
| Google Drive indisponible | Conserver la base Windows ; ne pas prétendre que la publication est faite |
| OAuth expiré/révoqué | Demander une réauthentification ; ne pas effacer les données locales |
| Internet absent sur Android | Afficher la dernière copie locale et son âge |
| Manifeste illisible | Conserver la copie locale et signaler l'échec |
| Publication partielle | Ne pas activer |
| Empreinte invalide | Rejeter le paquet |
| Signature/authenticité invalide | Rejeter le paquet |
| Schéma non compatible | Conserver la copie précédente et signaler la mise à jour requise |
| Espace local insuffisant | Ne pas supprimer la copie active ; signaler le manque d'espace |
| Compte Google différent/non autorisé | Refuser l'accès ; ne pas créer une base vide par défaut |

## 15. Interdictions explicites

Il est interdit de :
1. ouvrir le même fichier de base de données en lecture/écriture depuis Windows et Android via Google Drive ;
2. considérer la synchronisation du dossier Google Drive pour ordinateur comme un verrou ou une transaction de base ;
3. utiliser un fichier `database.lock` partagé pour coordonner les appareils ;
4. donner à Android des fonctions d'écriture métier ;
5. synchroniser des changements Android vers Windows ;
6. faire d'Android une deuxième source de vérité ;
7. publier un paquet avant que son transfert et sa vérification soient terminés ;
8. remplacer une copie locale valide par un fichier partiel ou invalide ;
9. ajouter un serveur, relais, fournisseur de synchronisation ou service cloud non approuvé ;
10. supposer que le chiffrement de Google Drive seul satisfait l'exigence de chiffrement applicatif.

## 16. Choix techniques non encore arrêtés

| Sujet | État |
|---|---|
| Moteur de base Windows | SQLite — confirmé par le propriétaire |
| Interface Windows | WPF avec C# et .NET — confirmé par le propriétaire |
| Application Android | .NET MAUI avec C# — confirmé par le propriétaire |
| Format de publication Android | Base SQLite autonome distincte de la base Windows, filtrée et en lecture seule sur Android — confirmé par OWN-016 |
| Modèle de données publié | À définir |
| API Google Drive et scopes OAuth | À définir |
| Organisation exacte du dossier Drive | À définir |
| Fréquence de publication Windows | À définir |
| Fréquence de vérification Android | À définir |
| Déclenchement manuel de l'actualisation | À définir |
| Algorithme et enveloppe de chiffrement | À définir |
| Gestion, partage et rotation des clés | À définir |
| Rétention des publications précédentes | À définir |
| Affichage des données et champs consultables | À définir |

Ces éléments ne doivent pas être décidés implicitement par l'implémentation.

## 17. Plan de vérification requis avant livraison

Les tests doivent couvrir au minimum :

1. Windows modifie une donnée et publie une nouvelle version.
2. Android détecte la nouvelle version et l'active après validation.
3. Android reste en lecture seule dans l'interface et dans la couche de données.
4. Windows est hors ligne pendant une modification, puis publie après reconnexion.
5. Android est hors ligne et consulte sa dernière copie valide.
6. Le téléchargement Android est interrompu : la copie précédente reste utilisable.
7. Un paquet altéré est rejeté.
8. Une publication chiffrée ne peut pas être lue sans la clé autorisée.
9. Un jeton OAuth révoqué entraîne une erreur explicite sans perte de la copie locale.
10. Un schéma incompatible n'écrase pas la copie locale.
11. Une restauration Windows génère une publication versionnée cohérente.
12. La date et la version affichées correspondent à la publication réellement activée.

Aucun de ces tests n'a été exécuté au moment de la rédaction.

## 18. État d'implémentation

- Architecture cible documentée : oui.
- Moteur de base Windows choisi : SQLite.
- Framework de l'application Windows choisi : WPF avec C# et .NET.
- Framework de l'application Android choisi : .NET MAUI avec C#.
- Base Windows créée ou inspectée : non.
- Format de publication Android : SQLite autonome distinct, confirmé par OWN-016.
- Application Windows créée : non.
- Application Android créée : non.
- Intégration Google Drive : non.
- Projet OAuth configuré : non.
- Clés de chiffrement générées : non.
- Synchronisation réelle testée : non.
- Tests hors ligne exécutés : non.
- Build .NET exécuté : non.

Ce document décrit une architecture cible et des exigences. Il ne constitue pas une preuve d'implémentation ou de fonctionnement.
