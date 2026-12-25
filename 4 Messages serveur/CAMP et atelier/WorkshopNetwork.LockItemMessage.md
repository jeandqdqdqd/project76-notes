---
type: "message"
role: "Demande à changer le niveau de serrure d'un objet"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 374
aliases: ["WorkshopNetwork::LockItemMessage"]
---
# WorkshopNetwork::LockItemMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à changer le niveau de serrure d'un objet.

- Sens : **Joueur → serveur**
- Numéro : 374
- Envoyé par : [[sub_140F1A9D0]]
- Envoi appelé par : `sub_140F23D90`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145F1A490`
- Lit et écrit ses données : `sub_1427BDB00`
- Cheat Engine : `Project76Profile.exe+F1A9D0`

## Données transportées

- `WorkshopID`
- `ItemID`
- `NewLockLevel`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
