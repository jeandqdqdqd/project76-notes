---
type: "message"
role: "Indique où en est le joueur dans son voyage"
categorie: "Téléportation et voyage"
sens: "Joueur → serveur"
numero: 386
aliases: ["Transporting::ClientStateMsg"]
---
# Transporting::ClientStateMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Téléportation et voyage]]

Indique où en est le joueur dans son voyage.

- Sens : **Joueur → serveur**
- Numéro : 386
- Envoyé par : [[sub_1427E7EA0]]
- Envoi appelé par : `sub_14273B800`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1464102B8`
- Lit et écrit ses données : `sub_1427E67A0`
- Cheat Engine : `Project76Profile.exe+27E7EA0`
- Nom trouvé dans le code : `Transporting::Client`

## Données transportées

- `ClientState`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
