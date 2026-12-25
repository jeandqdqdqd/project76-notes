---
type: "message"
role: "Demande ses droits sur un établi"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 203
aliases: ["WorkshopNetwork::RequestPermissionsForWorkbenchMsg"]
---
# WorkshopNetwork::RequestPermissionsForWorkbenchMsg

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande ses droits sur un établi.

- Sens : **Joueur → serveur**
- Numéro : 203
- Envoyé par : [[sub_142EE80E0]]
- Envoi appelé par : `sub_141223930`<br>`sub_142A01BA0`<br>`sub_142B19260`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14640DA58`
- Lit et écrit ses données : `sub_142775D80`
- Cheat Engine : `Project76Profile.exe+2EE80E0`

## Données transportées

- `WorkbenchID`
- `WorkshopID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
