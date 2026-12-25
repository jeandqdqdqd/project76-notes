---
type: "message"
role: "Dit si le déplacement de l'objet a réussi"
categorie: "Objets et inventaire"
sens: "Serveur → joueur"
numero: 153
---
# RequestTransferItemResultMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Dit si le déplacement de l'objet a réussi.

- Sens : **Serveur → joueur**
- Numéro : 153
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_142789F50`
- Vtable IDA : `0x146403DE8`
- Lit et écrit ses données : `sub_142776D80`
- Cheat Engine : `Project76Profile.exe+2789F50`

## Données transportées

- `ItemServerHandleID`
- `SourceContainerID`
- `DestinationContainerID`
- `InventoryItemEvent::TransferResult`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
