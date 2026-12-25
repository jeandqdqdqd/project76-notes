---
type: "message"
role: "Demande le contenu d'un distributeur de CAMP"
categorie: "Commerce"
sens: "Joueur → serveur"
numero: 49
aliases: ["SecureTradingCampVending::RequestCampVendingMachineInventory"]
---
# SecureTradingCampVending::RequestCampVendingMachineInventory

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Demande le contenu d'un distributeur de CAMP.

- Sens : **Joueur → serveur**
- Numéro : 49
- Envoyé par : [[sub_140EC9A50]]<br>[[sub_142070DB0]]<br>[[sub_1422E7750]]<br>[[sub_1422EE0A0]]
- Envoi appelé par : `sub_1422E39F0`<br>`sub_1422E42A0`<br>`sub_1422E4690`<br>`sub_1422E4C50`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F11110`
- Lit et écrit ses données : `sub_140EC9D70`
- Cheat Engine : `Project76Profile.exe+EC9A50`
- Nom trouvé dans le code : `CampVendingMenu::ProcessMessage`, `CampVendingMenu::ProcessMessage::UIMT_INVENTORY_UPDATE`, `OtherInventoryTypeDataModel::CampVendingMenu::UIMT_HIDE`

## Données transportées

- `VendingMachineId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
