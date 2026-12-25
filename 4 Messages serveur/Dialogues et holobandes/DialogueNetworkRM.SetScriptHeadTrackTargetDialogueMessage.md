---
type: "message"
role: "Fait regarder une cible par un personnage"
categorie: "Dialogues et holobandes"
sens: "Serveur → joueur"
numero: 389
aliases: ["DialogueNetworkRM::SetScriptHeadTrackTargetDialogueMessage"]
---
# DialogueNetworkRM::SetScriptHeadTrackTargetDialogueMessage

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Dialogues et holobandes]]

Fait regarder une cible par un personnage.

- Sens : **Serveur → joueur**
- Numéro : 389
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_140AA2810`
- Vtable IDA : `0x146412928`
- Lit et écrit ses données : `sub_142777B50`
- Cheat Engine : `Project76Profile.exe+AA2810`

## Données transportées

- `TrackingActorID`
- `TargetTrackID`
- `FaceTarget`
- `PreviousTargetID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
