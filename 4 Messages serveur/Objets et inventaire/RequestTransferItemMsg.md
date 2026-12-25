---
type: "message"
role: "Demande à déplacer un objet d'un conteneur à un autre"
categorie: "Objets et inventaire"
sens: "Joueur → serveur"
numero: 131
---
# RequestTransferItemMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Demande à déplacer un objet d'un conteneur à un autre.

- Sens : **Joueur → serveur**
- Numéro : 131
- Envoyé par : [[sub_1427A41B0]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146451168`
- Lit et écrit ses données : `sub_1427A6600`
- Cheat Engine : `Project76Profile.exe+27A41B0`

## Données transportées

- `bShouldSendResult`
- `bCreateIfMissing`
- `DestEntityId`
- `ItemServerHandleId`
- `StashAccessEntityId`
- `SourceEntityId`
- `bIsExpectingResult`
- `PlayerEntityId`
- `Count`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
