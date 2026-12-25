---
type: "message"
role: "Demande le détail du budget de construction"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 250
aliases: ["WorkshopNetwork::RequestWorkshopBudgetReportMessage"]
---
# WorkshopNetwork::RequestWorkshopBudgetReportMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande le détail du budget de construction.

- Sens : **Joueur → serveur**
- Numéro : 250
- Envoyé par : [[sub_140F1B1C0]]
- Envoi appelé par : [[sub_140EBD960]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A910`
- Lit et écrit ses données : `sub_1427C0F00`
- Cheat Engine : `Project76Profile.exe+F1B1C0`

## Données transportées

- `WorkshopID`
- `Workshop::Budget::BudgetReport::BudgetReportType`
- `ObjectID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
