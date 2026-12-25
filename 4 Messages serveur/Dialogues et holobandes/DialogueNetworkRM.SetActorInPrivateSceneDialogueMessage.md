---
type: "message"
role: "Place un personnage dans une scène privée ou l'en retire"
categorie: "Dialogues et holobandes"
sens: "Serveur → joueur"
numero: 396
aliases: ["DialogueNetworkRM::SetActorInPrivateSceneDialogueMessage"]
---
# DialogueNetworkRM::SetActorInPrivateSceneDialogueMessage

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Dialogues et holobandes]]

Place un personnage dans une scène privée ou l'en retire.

- Sens : **Serveur → joueur**
- Numéro : 396
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_140AA2980`
- Vtable IDA : `0x146412C30`
- Lit et écrit ses données : `sub_142777870`
- Cheat Engine : `Project76Profile.exe+AA2980`

## Données transportées

- `InPrivateScene`
- `TargetActorID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
