---
type: "message"
role: "Demande à fabriquer ou réparer un objet"
categorie: "Fabrication et recettes"
sens: "Joueur → serveur"
numero: 362
aliases: ["WorkbenchNet::RequestCreateConstructibleObjectMessage"]
---
# WorkbenchNet::RequestCreateConstructibleObjectMessage

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Fabrication et recettes]]

Demande à fabriquer ou réparer un objet.

- Sens : **Joueur → serveur**
- Numéro : 362
- Envoyé par : [[sub_1427EBA80]]
- Envoi appelé par : `sub_140AF1BE0`<br>[[sub_14230CD50]]<br>`sub_142323E70`<br>`sub_142323F60`<br>… (5 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146475008`
- Lit et écrit ses données : `sub_1427EBE60`
- Cheat Engine : `Project76Profile.exe+27EBA80`

## Données transportées

- `ItemInstanceLevel`
- `ItemId`
- `Repair`
- `ItemAtomicModID`
- `ItemCraftingQuantity`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
