---
type: "message"
role: "Demande à lire ou arrêter une holobande"
categorie: "Dialogues et holobandes"
sens: "Joueur → serveur"
numero: 256
aliases: ["DialogueNetworkRM::PlayStopHolotapeMessage"]
---
# DialogueNetworkRM::PlayStopHolotapeMessage

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Dialogues et holobandes]]

Demande à lire ou arrêter une holobande.

- Sens : **Joueur → serveur**
- Numéro : 256
- Envoyé par : [[sub_140AA1370]]
- Envoi appelé par : `sub_142A46750`<br>`sub_142A46A20`<br>`sub_142A46B60`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145E4DD20`
- Lit et écrit ses données : `sub_140AA4820`
- Cheat Engine : `Project76Profile.exe+AA1370`

## Données transportées

- `NoteFormId`
- `bStart`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
