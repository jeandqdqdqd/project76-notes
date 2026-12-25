---
type: "message"
role: "Prévient qu'un test automatique est fini"
categorie: "Tests et développement"
sens: "Joueur → serveur"
numero: 141
---
# DebugGameplayAutoTestComplete

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Tests et développement]]

Prévient qu'un test automatique est fini.

- Sens : **Joueur → serveur**
- Numéro : 141
- Envoyé par : [[sub_141C8FB30]]
- Envoi appelé par : [[sub_141C8F850]]<br>`sub_141C90C50`<br>`sub_141C90ED0`<br>`sub_141C90F90`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1462293E0`
- Lit et écrit ses données : `sub_141C923C0`
- Cheat Engine : `Project76Profile.exe+1C8FB30`

## Données transportées

- `m_succeeded`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
