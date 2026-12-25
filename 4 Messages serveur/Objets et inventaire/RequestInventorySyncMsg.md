---
type: "message"
role: "Demande l'inventaire à jour d'un conteneur"
categorie: "Objets et inventaire"
sens: "Joueur → serveur"
numero: 313
---
# RequestInventorySyncMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Demande l'inventaire à jour d'un conteneur.

- Sens : **Joueur → serveur**
- Numéro : 313
- Envoyé par : [[sub_141892AF0]]<br>[[sub_141B10DC0]]<br>[[sub_1422953D0]]<br>[[sub_1426D9EC0]]
- Envoi appelé par : `sub_140EDA470`<br>`sub_141B148A0`<br>`sub_142071AE0`<br>[[sub_142275060]]<br>… (8 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1461B3958`
- Lit et écrit ses données : `sub_14278E870`
- Cheat Engine : `Project76Profile.exe+1892AF0`

## Données transportées

- `m_containerEntityId`
- `m_forceFullSync`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
