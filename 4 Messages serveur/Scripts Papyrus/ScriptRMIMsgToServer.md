---
type: "message"
role: "Demande à lancer une fonction d'un script Papyrus sur le serveur"
categorie: "Scripts Papyrus"
sens: "Joueur → serveur"
numero: 20
---
# ScriptRMIMsgToServer

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Scripts Papyrus]]

Demande à lancer une fonction d'un script Papyrus sur le serveur.

- Sens : **Joueur → serveur**
- Numéro : 20
- Envoyé par : [[sub_1427B7F10]]
- Envoi appelé par : [[sub_1430B8C70]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14640F9F8`
- Lit et écrit ses données : `sub_1427B7260`
- Cheat Engine : `Project76Profile.exe+27B7F10`

## Données transportées

- `m_entityId`
- `m_scriptName`
- `m_functionName`
- `paramSize`

## Famille

- Parent : [[ScriptRMIMsg]]
- Tous les parents : [[ScriptRMIMsg]], [[BaseGameNetworkMessage]]
