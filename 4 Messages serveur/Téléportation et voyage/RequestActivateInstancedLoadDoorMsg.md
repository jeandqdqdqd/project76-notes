---
type: "message"
role: "Demande à entrer par la porte d'une zone privée"
categorie: "Téléportation et voyage"
sens: "Joueur → serveur"
numero: 187
---
# RequestActivateInstancedLoadDoorMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Téléportation et voyage]]

Demande à entrer par la porte d'une zone privée.

- Sens : **Joueur → serveur**
- Numéro : 187
- Envoyé par : [[sub_14278ABF0]]
- Envoi appelé par : [[sub_141E5E640]]<br>`sub_141E5E8F0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146451C90`
- Lit et écrit ses données : `sub_14278AAE0`
- Cheat Engine : `Project76Profile.exe+278ABF0`
- Nom trouvé dans le code : `RequestActivateInstancedLoadDoorMsg::RequestActivateInstancedLoadDoorOnServer`

## Données transportées

- `m_targetObjectEID`
- `InstanceEntranceOption`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
