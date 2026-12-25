---
type: "message"
role: "Envoie la version du jeu et des informations sur ses fichiers"
categorie: "Contrôles et anti-triche"
sens: "Joueur → serveur"
numero: 99
aliases: ["ArchiveValidation::ChallengeRequestMsg"]
---
# ArchiveValidation::ChallengeRequestMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Contrôles et anti-triche]]

Envoie la version du jeu et des informations sur ses fichiers.

- Sens : **Joueur → serveur**
- Numéro : 99
- Envoyé par : [[sub_140D2F490]]
- Envoi appelé par : [[sub_1425AD360]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145EC5020`
- Lit et écrit ses données : `sub_140D30CB0`
- Cheat Engine : `Project76Profile.exe+D2F490`

## Données transportées

- `BuildVersion`
- `MasterFileCRC`
- `ModsCRC`
- `NumRegisteredArchives`
- `ArchiveStatsA`
- `UnrecognizedArchivesA`
- `CGMMainArchiveStatsA`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
