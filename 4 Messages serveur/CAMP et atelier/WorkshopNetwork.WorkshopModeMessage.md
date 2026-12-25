---
type: "message"
role: "Demande à entrer en mode atelier ou à en sortir"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 223
aliases: ["WorkshopNetwork::WorkshopModeMessage"]
---
# WorkshopNetwork::WorkshopModeMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à entrer en mode atelier ou à en sortir.

- Sens : **Joueur → serveur**
- Numéro : 223
- Envoyé par : [[sub_140F19F90]]<br>[[sub_140F1A000]]
- Envoi appelé par : `sub_140E71230`<br>`sub_140EDE920`<br>[[sub_140F26AC0]]<br>`sub_140F28AC0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A790`
- Lit et écrit ses données : `sub_1427BE3F0`
- Cheat Engine : `Project76Profile.exe+F19F90`

## Données transportées

- `WorkshopID`
- `RequestStart`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
