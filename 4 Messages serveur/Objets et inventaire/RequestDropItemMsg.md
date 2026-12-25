---
type: "message"
role: "Demande à jeter un objet au sol"
categorie: "Objets et inventaire"
sens: "Joueur → serveur"
numero: 39
---
# RequestDropItemMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Demande à jeter un objet au sol.

- Sens : **Joueur → serveur**
- Numéro : 39
- Envoyé par : [[sub_140D8F560]]<br>[[sub_14279E660]]
- Envoi appelé par : `sub_140D8E530`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145ED0618`
- Lit et écrit ses données : `sub_140D909F0`
- Cheat Engine : `Project76Profile.exe+D8F560`

## Données transportées

- `m_serverHandleId`
- `m_count`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
