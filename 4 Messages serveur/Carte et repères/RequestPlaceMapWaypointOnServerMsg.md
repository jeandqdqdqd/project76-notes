---
type: "message"
role: "Demande à poser une destination sur la carte"
categorie: "Carte et repères"
sens: "Joueur → serveur"
numero: 7
---
# RequestPlaceMapWaypointOnServerMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Carte et repères]]

Demande à poser une destination sur la carte.

- Sens : **Joueur → serveur**
- Numéro : 7
- Envoyé par : [[sub_14278C740]]
- Envoi appelé par : [[sub_142380250]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1464061D8`
- Lit et écrit ses données : `sub_142776170`
- Cheat Engine : `Project76Profile.exe+278C740`

## Données transportées

- `m_mapPosition.x`
- `m_mapPosition.y`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
