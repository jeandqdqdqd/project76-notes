---
type: "message"
role: "Demande à fermer le distributeur"
categorie: "Commerce"
sens: "Joueur → serveur"
numero: 98
aliases: ["SecureTradingCampVending::RequestPlayerVendingEnd"]
---
# SecureTradingCampVending::RequestPlayerVendingEnd

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Demande à fermer le distributeur.

- Sens : **Joueur → serveur**
- Numéro : 98
- Envoyé par : [[sub_1422E69D0]]<br>[[sub_1422E7750]]
- Envoi appelé par : `sub_14206DF90`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146326CF0`
- Lit et écrit ses données : `sub_1422EF1E0`
- Cheat Engine : `Project76Profile.exe+22E69D0`
- Nom trouvé dans le code : `CampVendingMenu::ProcessMessage`, `CampVendingMenu::ProcessMessage::UIMT_INVENTORY_UPDATE`, `OtherInventoryTypeDataModel::CampVendingMenu::UIMT_HIDE`

## Données transportées

- `VendingMachineId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
