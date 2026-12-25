---
type: "message"
role: "Affiche l'objet donné par un distributeur de CAMP"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 414
aliases: ["SecureTradingCampVending::ShowCampDispenserResultMsg"]
---
# SecureTradingCampVending::ShowCampDispenserResultMsg

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Affiche l'objet donné par un distributeur de CAMP.

- Sens : **Serveur → joueur**
- Numéro : 414
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427B0320`
- Vtable IDA : `0x146403290`
- Lit et écrit ses données : `sub_142777DE0`
- Cheat Engine : `Project76Profile.exe+27B0320`

## Données transportées

- `DispensedItemFormId`
- `DispenserFormId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
