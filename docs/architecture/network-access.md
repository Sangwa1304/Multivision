# Multivision — Accès distant privé sans abonnement

- Version : 0.1
- Statut : conception technique préliminaire ; contraintes confirmées, déploiement non vérifié
- Date : 2026-12-18
- Décisions liées : OWN-006, OWN-007, OWN-008, OWN-009
- Référentiel : `docs/architecture/architecture-baseline.md`

## 1. Objectif

Permettre à l'application Android de joindre le PC Windows hébergeant Multivision depuis n'importe quel endroit, sans abonnement VPN, sans service cloud tiers et sans relais hébergé qui stockerait ou transporterait les données.

Le PC Windows reste le serveur applicatif et l'unique autorité des données. Le VPN fournit uniquement un réseau privé chiffré entre les appareils autorisés.

## 2. Contraintes approuvées

- Un seul PC Windows héberge le système central.
- Android accède uniquement aux fonctions client autorisées : consultation, création et modification.
- Aucun accès SQL direct depuis Android.
- Aucun service cloud, relais tiers ou abonnement VPN.
- Les opérations mobiles non confirmées restent en attente sur Android.
- Le journal d'audit central est écrit par Windows après validation de chaque opération.

## 3. Piste technique

WireGuard est le candidat privilégié pour le VPN auto-hébergé. Le protocole utilise des clés publiques et privées pour authentifier les pairs et chiffrer les paquets du tunnel. Il ne fournit toutefois pas à lui seul un serveur de rendez-vous, un relais NAT ou une infrastructure de gestion des appareils. Les pairs doivent disposer d'un chemin réseau permettant d'atteindre au moins un endpoint.

Sources primaires :
- WireGuard, présentation du fonctionnement : https://www.wireguard.com/
- WireGuard, guide de démarrage et gestion NAT/keepalive : https://www.wireguard.com/quickstart/

Le choix définitif de WireGuard comme produit/protocole de déploiement reste à confirmer après vérification du réseau du site Windows. L'approbation porte actuellement sur le principe d'un VPN privé sans abonnement.

## 4. Topologie cible si le réseau le permet

1. WireGuard fonctionne sur le PC Windows ou sur un équipement réseau local contrôlé par le propriétaire.
2. Le routeur du site transmet uniquement le trafic UDP du VPN vers cet endpoint, si une redirection est nécessaire et possible.
3. Chaque téléphone Android dispose de sa propre paire de clés et d'une adresse VPN dédiée.
4. Le pare-feu Windows autorise l'API Multivision uniquement depuis l'interface ou le sous-réseau VPN.
5. L'API applicative Windows reste inaccessible directement depuis l'Internet public.
6. Les clés privées ne sont jamais partagées entre appareils et ne sont jamais inscrites dans les journaux.
7. La révocation d'un téléphone consiste à retirer son pair et ses autorisations côté Windows/VPN.

Cette topologie ne présume pas que le routeur, l'adresse IP ou le fournisseur d'accès actuels la rendent possible.

## 5. Conditions réseau à vérifier

### 5.1 Adresse publique et NAT

Pour qu'un téléphone situé à l'extérieur puisse initier une connexion vers le site Windows, il faut qu'un endpoint VPN soit joignable depuis Internet. Les conditions possibles sont :

- une adresse IPv4 publique sur le routeur, avec redirection UDP vers l'endpoint VPN ;
- ou une connectivité IPv6 publique correctement routée et filtrée par pare-feu.

Une adresse IPv4 privée sur l'interface WAN du routeur, ou une adresse située dans les plages CGNAT, indique généralement un NAT supplémentaire géré par l'opérateur. Dans ce cas, une simple redirection de port sur le routeur du client ne suffit pas.

### 5.2 Conséquence d'un CGNAT ou d'un blocage opérateur

Si l'opérateur place la connexion derrière un CGNAT et ne fournit ni IPv4 publique ni IPv6 entrante utilisable, le PC ne peut pas être joint directement depuis Internet par une connexion entrante classique.

Sans abonnement, sans relais externe et sans équipement public déjà disponible et contrôlé par le propriétaire, il n'existe pas de solution universelle garantissant l'accès distant dans cette situation. Il faudra alors demander à l'opérateur une option d'adresse publique/IPv6 sans surcoût, ou revoir explicitement la contrainte avec le propriétaire. Aucun contournement payant ou cloud ne sera introduit implicitement.

### 5.3 Adresse IP dynamique

Si l'adresse publique change, l'endpoint configuré sur Android peut devenir obsolète. Une mise à jour automatique par DNS dynamique implique généralement un service DNS tiers ou une infrastructure DNS contrôlée. Pour respecter strictement l'absence de service tiers, la mise à jour manuelle de l'adresse est le repli possible, mais elle réduit le confort et peut interrompre l'accès jusqu'à actualisation.

## 6. Contrôles de sécurité obligatoires

- Une paire de clés distincte par appareil.
- Aucun secret privé partagé entre Android et Windows.
- Liste d'autorisation explicite des pairs.
- Révocation immédiate d'un appareil perdu ou retiré.
- Pare-feu Windows : API autorisée uniquement depuis le réseau VPN.
- API authentifiant aussi l'utilisateur, indépendamment du tunnel VPN.
- Autorisations vérifiées côté Windows pour chaque action.
- TLS sur l'API même à l'intérieur du VPN, avec validation stricte du certificat.
- Pas d'exposition du port SQL ni du port de l'interface d'administration sur Internet.
- Journal d'audit sans mots de passe, jetons, clés privées ni données personnelles superflues.
- Sauvegardes protégées et procédure de restauration vérifiée.

Le VPN ne remplace ni l'authentification applicative ni les autorisations métier.

## 7. Plan de vérification réseau

À exécuter sur le site qui hébergera le PC Windows, avant toute configuration publique :

| Contrôle | Résultat attendu | Statut |
|---|---|---|
| Adresse WAN du routeur | Adresse publique IPv4 ou IPv6 entrante exploitable | À vérifier sur site |
| Comparaison WAN / adresse Internet observée | Pas de CGNAT IPv4 bloquant, ou IPv6 entrante fonctionnelle | À vérifier |
| Accès à l'administration du routeur | Autorisation de configurer pare-feu et redirection UDP si nécessaire | À vérifier |
| Politique opérateur | Trafic UDP entrant autorisé | À vérifier |
| Stabilité de l'alimentation | PC et routeur restent alimentés pendant les périodes d'accès | À confirmer |
| Pare-feu Windows | Seul le trafic VPN autorisé atteint l'API | À configurer et tester |
| Connexion depuis réseau mobile | Android atteint le tunnel et l'API depuis un réseau extérieur | Test réel requis |
| Révocation | Un pair supprimé ne peut plus établir le tunnel | Test réel requis |

Aucune de ces vérifications n'a été exécutée sur le réseau réel du propriétaire. Aucun accès à son routeur ou à son PC n'a été effectué.

## 8. Informations nécessaires au déploiement

Pour établir la faisabilité, il faudra relever localement :

- le fournisseur d'accès Internet du site Windows ;
- le type d'accès (fibre, câble, DSL, 4G/5G fixe, autre) ;
- l'adresse WAN affichée par le routeur, en masquant les derniers octets dans tout échange public ;
- si le routeur indique une IPv4 publique, une IPv4 privée ou une IPv6 globale ;
- la possibilité d'administrer le routeur et de configurer le pare-feu ;
- si le PC Windows peut rester allumé et connecté.

Ne jamais publier une adresse IP publique complète, une configuration VPN, un QR code WireGuard ou une clé privée dans un dépôt public, un ticket ou une conversation non sécurisée.

## 9. Décision et risques

Décision confirmée : VPN privé sans abonnement, sans service cloud ni relais tiers.

Proposition technique : WireGuard auto-hébergé, sous réserve de compatibilité avec le réseau réel.

Risque bloquant : l'absence d'endpoint public joignable (CGNAT sans IPv6 entrante ou filtrage opérateur) rend impossible la connexion distante directe dans les contraintes actuelles. Ce risque ne peut pas être résolu par du code dans l'application.

## 10. État de vérification

- Documentation WireGuard consultée : oui.
- Architecture réseau réelle inspectée : non.
- Routeur configuré : non.
- Clés générées : non.
- Tunnel établi : non.
- Tests depuis Android sur réseau mobile : non.
- Déploiement applicatif : non.

Ce document est une spécification de préparation, pas une preuve que le VPN fonctionne déjà.
