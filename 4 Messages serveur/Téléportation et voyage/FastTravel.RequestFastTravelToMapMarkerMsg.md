---
type: "message"
role: "Demande un voyage rapide vers un repère de la carte"
categorie: "Téléportation et voyage"
sens: "Joueur → serveur"
numero: 175
aliases: ["FastTravel::RequestFastTravelToMapMarkerMsg"]
---
# FastTravel::RequestFastTravelToMapMarkerMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Téléportation et voyage]]

Demande un voyage rapide vers un repère de la carte.

- Sens : **Joueur → serveur**
- Numéro : 175
- Envoyé par : [[sub_142493300]]<br>[[sub_1425DA2B0]]<br>[[sub_142F34BE0]]
- Envoi appelé par : `sub_142493090`<br>`sub_1424937A0`<br>`sub_1424959E0`<br>[[sub_1425DA420]]<br>… (5 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146369AC8`
- Lit et écrit ses données : `sub_1427E95C0`
- Cheat Engine : `Project76Profile.exe+2493300`

## Données transportées

- `MapMarkerID`
- `EventInstanceID`
- `InstanceEntranceOption`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
