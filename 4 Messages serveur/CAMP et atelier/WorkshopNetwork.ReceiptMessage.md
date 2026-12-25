---
type: "message"
role: "Répond à une action d'atelier : réussie ou refusée"
categorie: "CAMP et atelier"
sens: "Serveur → joueur"
numero: 67
aliases: ["WorkshopNetwork::ReceiptMessage"]
---
# WorkshopNetwork::ReceiptMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Répond à une action d'atelier : réussie ou refusée.

- Sens : **Serveur → joueur**
- Numéro : 67
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427BEFA0`
- Vtable IDA : `0x1463D8318`
- Lit et écrit ses données : `sub_1427BE7B0`
- Cheat Engine : `Project76Profile.exe+27BEFA0`

## Données transportées

- `ItemFormID`
- `RequestType`
- `Operation`
- `ResponseCode`
- `BuildRepairItemCounts.BuildCount`
- `componentCount`
- `rcomponent.ComponentID`
- `rcomponent.RequiredCount`
- `rcomponent.AvailableCount`
- `rcomponent.AvailableCountAtWorkshop`
- `component.ComponentID`
- `component.RequiredCount`
- `component.AvailableCount`
- `component.AvailableCountAtWorkshop`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
