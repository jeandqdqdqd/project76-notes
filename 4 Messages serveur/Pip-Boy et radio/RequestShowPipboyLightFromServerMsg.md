---
type: "message"
role: "Demande à allumer ou éteindre la lampe du Pip-Boy"
categorie: "Pip-Boy et radio"
sens: "Joueur → serveur"
numero: 347
---
# RequestShowPipboyLightFromServerMsg

Système : [[Interface et Pip-Boy]] · Catégorie : [[Messages serveur - Pip-Boy et radio]]

Demande à allumer ou éteindre la lampe du Pip-Boy.

- Sens : **Joueur → serveur**
- Numéro : 347
- Envoyé par : [[sub_14278C660]]
- Envoi appelé par : `sub_14188E3D0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146405EF8`
- Lit et écrit ses données : `sub_142776CA0`
- Cheat Engine : `Project76Profile.exe+278C660`

## Données transportées

- `m_showLight`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
