---
type: "message"
role: "Demande à renommer un objet"
categorie: "Fabrication et recettes"
sens: "Joueur → serveur"
numero: 21
aliases: ["WorkbenchNet::RequestRenameItemMsg"]
---
# WorkbenchNet::RequestRenameItemMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Fabrication et recettes]]

Demande à renommer un objet.

- Sens : **Joueur → serveur**
- Numéro : 21
- Envoyé par : [[sub_1427EBB00]]<br>(prépare le message, envoi non suivi)
- Envoi appelé par : `sub_142324180`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146411640`
- Lit et écrit ses données : `sub_1427EC400`
- Cheat Engine : `Project76Profile.exe+27EC400`

## Données transportées

- `Name`
- `ItemServerHandleId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
