---
type: "message"
role: "Demande à réserver un objet avant de le modifier"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 60
aliases: ["WorkshopNetwork::ReserveItemMessage"]
---
# WorkshopNetwork::ReserveItemMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à réserver un objet avant de le modifier.

- Sens : **Joueur → serveur**
- Numéro : 60
- Envoyé par : [[sub_140F1C280]]
- Envoi appelé par : `sub_140F1ABE0`<br>`sub_140F1ABF0`<br>`sub_140F1ADF0`<br>`sub_140F1AE00`<br>… (7 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F19F90`
- Lit et écrit ses données : `sub_1427BCCA0`
- Cheat Engine : `Project76Profile.exe+F1C280`
- Nom trouvé dans le code : `WorkshopNetwork::RequestReserveItem`

## Données transportées

- `ItemID`
- `Operation`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
