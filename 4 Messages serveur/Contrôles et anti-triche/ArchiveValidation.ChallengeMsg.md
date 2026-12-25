---
type: "message"
role: "Demande de vérifier des morceaux de fichiers"
categorie: "Contrôles et anti-triche"
sens: "Serveur → joueur"
numero: 330
aliases: ["ArchiveValidation::ChallengeMsg"]
---
# ArchiveValidation::ChallengeMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Contrôles et anti-triche]]

Demande de vérifier des morceaux de fichiers.

- Sens : **Serveur → joueur**
- Numéro : 330
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_140D315E0`
- Vtable IDA : `0x145EC50A0`
- Lit et écrit ses données : `sub_140D31280`
- Cheat Engine : `Project76Profile.exe+D315E0`

## Données transportées

- `numSerializedArchives`
- `numChunks`
- `archiveChunksA[ chunkIdx ]`
- `Offset`
- `Size`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
