---
type: "message"
role: "Crée une zone privée (instance) dans un lieu"
categorie: "Téléportation et voyage"
sens: "Serveur → joueur"
numero: 377
---
# CreateInstancedCellInLocationMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Téléportation et voyage]]

Crée une zone privée (instance) dans un lieu.

- Sens : **Serveur → joueur**
- Numéro : 377
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_142794460`
- Vtable IDA : `0x14640BB78`
- Lit et écrit ses données : `sub_142794280`
- Cheat Engine : `Project76Profile.exe+2794460`

## Données transportées

- `LocationId`
- `Data`
- `OwningPlayerID`
- `InstancedLocType`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
