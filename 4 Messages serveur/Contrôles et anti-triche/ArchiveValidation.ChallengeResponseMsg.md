---
type: "message"
role: "Répond à la vérification des fichiers"
categorie: "Contrôles et anti-triche"
sens: "Joueur → serveur"
numero: 111
aliases: ["ArchiveValidation::ChallengeResponseMsg"]
---
# ArchiveValidation::ChallengeResponseMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Contrôles et anti-triche]]

Répond à la vérification des fichiers.

- Sens : **Joueur → serveur**
- Numéro : 111
- Envoyé par : [[sub_140D34D00]]<br>(prépare le message, envoi non suivi)
- Envoi appelé par : `sub_140D30440`<br>`sub_140D34EE0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145EC5120`
- Lit et écrit ses données : `sub_140D31800`
- Cheat Engine : `Project76Profile.exe+D31800`

## Données transportées

- `numSerializedArchives`
- `ArchiveValidationA[ archiveIdx ]`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
