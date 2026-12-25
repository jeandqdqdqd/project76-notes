---
type: "message"
role: "Tourne la caméra vers une cible pendant le dialogue"
categorie: "Dialogues et holobandes"
sens: "Serveur → joueur"
numero: 106
aliases: ["DialogueNetworkRM::DialogueCameraMovementMsg"]
---
# DialogueNetworkRM::DialogueCameraMovementMsg

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Dialogues et holobandes]]

Tourne la caméra vers une cible pendant le dialogue.

- Sens : **Serveur → joueur**
- Numéro : 106
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_140AA1F10`
- Vtable IDA : `0x1464121C0`
- Lit et écrit ses données : `sub_14276FB60`
- Cheat Engine : `Project76Profile.exe+AA1F10`

## Données transportées

- `TargetEntityID`
- `TargetOverride`
- `TrackTarget`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
