---
type: "message"
role: "Demande à recycler un objet à l'établi"
categorie: "Fabrication et recettes"
sens: "Joueur → serveur"
numero: 349
aliases: ["WorkbenchNet::RequestScrapItemMessage"]
---
# WorkbenchNet::RequestScrapItemMessage

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Fabrication et recettes]]

Demande à recycler un objet à l'établi.

- Sens : **Joueur → serveur**
- Numéro : 349
- Envoyé par : [[sub_1427EB790]]<br>[[sub_1427EB7E0]]
- Envoi appelé par : `sub_14232E960`<br>`sub_1423340F0`<br>`sub_142E78B10`<br>`sub_142E7AC30`<br>… (5 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146411540`
- Lit et écrit ses données : `sub_1427EBB80`
- Cheat Engine : `Project76Profile.exe+27EB790`

## Données transportées

- `hFurniture`
- `ItemId`
- `Quantity`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
