---
type: "message"
role: "Répond à la demande de mode atelier, avec les droits et le budget"
categorie: "CAMP et atelier"
sens: "Serveur → joueur"
numero: 245
aliases: ["WorkshopNetwork::WorkshopModeReceiptMessage"]
---
# WorkshopNetwork::WorkshopModeReceiptMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Répond à la demande de mode atelier, avec les droits et le budget.

- Sens : **Serveur → joueur**
- Numéro : 245
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427BFB70`
- Vtable IDA : `0x14640D8D8`
- Lit et écrit ses données : `sub_1427BF590`
- Cheat Engine : `Project76Profile.exe+27BFB70`

## Données transportées

- `WorkshopID`
- `Status`
- `WorkshopState`
- `Permissions`
- `Budget`
- `count`
- `formID`
- `formCount`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
