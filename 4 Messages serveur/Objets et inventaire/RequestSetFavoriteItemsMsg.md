---
type: "message"
role: "Enregistre les objets favoris et leurs raccourcis"
categorie: "Objets et inventaire"
sens: "Joueur → serveur"
numero: 244
---
# RequestSetFavoriteItemsMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Enregistre les objets favoris et leurs raccourcis.

- Sens : **Joueur → serveur**
- Numéro : 244
- Envoyé par : [[sub_142789F70]]
- Envoi appelé par : `sub_142E9C0E0`<br>`sub_142E9C9B0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1464041D8`
- Lit et écrit ses données : `sub_1427769E0`
- Cheat Engine : `Project76Profile.exe+2789F70`

## Données transportées

- `m_itemList`
- `m_quickKeyList`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
