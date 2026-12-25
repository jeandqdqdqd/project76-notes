---
type: "message"
role: "Active ou coupe un récepteur radio"
categorie: "Pip-Boy et radio"
sens: "Serveur → joueur"
numero: 242
---
# SetReceiversActive

Système : [[Interface et Pip-Boy]] · Catégorie : [[Messages serveur - Pip-Boy et radio]]

Active ou coupe un récepteur radio.

- Sens : **Serveur → joueur**
- Numéro : 242
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427B6D10`
- Vtable IDA : `0x14640F2E8`
- Lit et écrit ses données : `sub_1427779E0`
- Cheat Engine : `Project76Profile.exe+27B6D10`

## Données transportées

- `ReceiverID`
- `DesiredState`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
