---
type: "message"
role: "Demande à recevoir un objet, avec une quantité"
categorie: "Objets et inventaire"
sens: "Joueur → serveur"
numero: 17
---
# RequestGrantItem

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Demande à recevoir un objet, avec une quantité.

- Sens : **Joueur → serveur**
- Numéro : 17
- Envoyé par : [[sub_1426F8680]]
- Envoi appelé par : [[sub_1425AA860]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14640CC38`
- Lit et écrit ses données : `sub_142775790`
- Cheat Engine : `Project76Profile.exe+26F8680`

## Données transportées

- `ItemId`
- `Count`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
