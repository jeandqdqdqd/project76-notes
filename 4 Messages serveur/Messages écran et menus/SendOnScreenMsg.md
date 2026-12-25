---
type: "message"
role: "Affiche un grand message à l'écran"
categorie: "Messages écran et menus"
sens: "Serveur → joueur"
numero: 425
---
# SendOnScreenMsg

Système : [[Interface et Pip-Boy]] · Catégorie : [[Messages serveur - Messages écran et menus]]

Affiche un grand message à l'écran.

- Sens : **Serveur → joueur**
- Numéro : 425
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_142799C30`
- Vtable IDA : `0x14640D3E8`
- Lit et écrit ses données : `sub_142777620`
- Cheat Engine : `Project76Profile.exe+2799C30`

## Données transportées

- `Message`
- `OnScreenMessage::OverlayMessageType`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
