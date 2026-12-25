---
type: "message"
role: "Prévient qu'un joueur est à terre"
categorie: "Mort, réanimation et duels"
sens: "Serveur → joueur"
numero: 219
---
# NetPlayerDownMsg

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Mort, réanimation et duels]]

Prévient qu'un joueur est à terre.

- Sens : **Serveur → joueur**
- Numéro : 219
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : [[sub_14278E220]]
- Vtable IDA : `0x1464088D8`
- Lit et écrit ses données : `sub_1427712A0`
- Cheat Engine : `Project76Profile.exe+278E220`

## Données transportées

- `KillerId`
- `VictimId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
