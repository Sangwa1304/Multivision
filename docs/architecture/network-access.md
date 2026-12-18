# Multivision — Ancienne architecture d'accès distant VPN (supersédée)

- Version : 0.2
- Statut : **SUPERSEDÉE — ne pas utiliser pour les nouvelles implémentations**
- Date de supersession : 2026-12-18
- Document de remplacement : [google-drive-sync.md](google-drive-sync.md)
- Baseline actuelle : [architecture-baseline.md](architecture-baseline.md)

## 1. Avis de supersession

Le propriétaire a abandonné l'approche de connexion directe Android-Windows par VPN.

L'architecture actuelle utilise Google Drive, dans le compte Google autorisé, comme stockage des publications et moyen de synchronisation. Windows est l'unique autorité d'écriture. Android est strictement en lecture seule.

**Ce document est conservé uniquement comme historique de conception. Il ne définit plus le comportement attendu de Multivision.**

## 2. Décisions qui remplacent l'ancien modèle

- Aucun tunnel VPN n'est requis pour la synchronisation Android.
- Aucun accès direct Android vers l'API ou la base Windows n'est requis.
- Android ne crée, ne modifie ni ne supprime les données métier.
- Windows publie des instantanés cohérents et chiffrés vers Google Drive.
- Android télécharge et vérifie les publications, puis les utilise en lecture seule.
- Android conserve la dernière copie locale valide en mode hors ligne.
- Google Drive est l'exception cloud explicitement autorisée par le propriétaire ; aucun autre relais ou service cloud ne peut être ajouté sans approbation.

Consulter [google-drive-sync.md](google-drive-sync.md) pour toutes les règles normatives actuelles.

## 3. Historique

L'ancien document décrivait une communication directe par VPN privé sans abonnement, avec WireGuard comme candidat. Cette piste dépendait d'une adresse publique joignable, de la configuration du routeur et de l'absence de blocage CGNAT.

Cette piste est abandonnée. Aucune configuration WireGuard, aucun tunnel et aucun test réseau n'ont été réalisés selon les informations disponibles au moment de la supersession.

Ne pas reprendre les étapes, hypothèses ou contraintes de déploiement VPN de l'ancien plan, sauf nouvelle décision explicite du propriétaire.
