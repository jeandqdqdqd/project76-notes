---
type: "message"
role: "Demande à recycler plusieurs objets à l'établi"
categorie: "Fabrication et recettes"
sens: "Joueur → serveur"
numero: 350
aliases: ["WorkbenchNet::RequestScrapItemBatchMessage"]
---
# WorkbenchNet::RequestScrapItemBatchMessage

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Fabrication et recettes]]

Demande à recycler plusieurs objets à l'établi.

- Sens : **Joueur → serveur**
- Numéro : 350
- Envoyé par : [[sub_1427EB7E0]]
- Envoi appelé par : `sub_142E7AC30`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1464115C0`
- Lit et écrit ses données : `sub_1427EBD00`
- Cheat Engine : `Project76Profile.exe+27EB7E0`

## Données transportées

- `hFurniture`
- `Items`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
