---
type: "message"
role: "Demande à réapparaître après la mort"
categorie: "Mort, réanimation et duels"
sens: "Joueur → serveur"
numero: 180
aliases: ["Transporting::RequestResurrectFromServerMsg"]
---
# Transporting::RequestResurrectFromServerMsg

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Mort, réanimation et duels]]

Demande à réapparaître après la mort.

- Sens : **Joueur → serveur**
- Numéro : 180
- Envoyé par : [[sub_1427E9420]]
- Envoi appelé par : `sub_14139CC70`<br>`sub_1422F94D0`<br>[[sub_1425DA2B0]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1464109B8`
- Lit et écrit ses données : `sub_142776750`
- Cheat Engine : `Project76Profile.exe+27E9420`

## Données transportées

- `RespawnLocationType`
- `RequestResurrectState`
- `m_fastTravelMarkerEID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
