---
type: "message"
role: "Lance une fonction d'un script Papyrus chez le joueur"
categorie: "Scripts Papyrus"
sens: "Serveur → joueur"
numero: 364
---
# ScriptRMIMsgToClient

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Scripts Papyrus]]

Lance une fonction d'un script Papyrus chez le joueur.

- Sens : **Serveur → joueur**
- Numéro : 364
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427B74F0`
- Vtable IDA : `0x14640F978`
- Lit et écrit ses données : `sub_1427B7260`
- Cheat Engine : `Project76Profile.exe+27B74F0`

## Données transportées

- `m_entityId`
- `m_scriptName`
- `m_functionName`
- `paramSize`

## Famille

- Parent : [[ScriptRMIMsg]]
- Tous les parents : [[ScriptRMIMsg]], [[BaseGameNetworkMessage]]
