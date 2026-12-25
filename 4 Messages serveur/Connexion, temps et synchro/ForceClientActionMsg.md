---
type: "message"
role: "Oblige le jeu du joueur à faire une action, après un délai"
categorie: "Connexion, temps et synchro"
sens: "Serveur → joueur"
numero: 427
---
# ForceClientActionMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Connexion, temps et synchro]]

Oblige le jeu du joueur à faire une action, après un délai.

- Sens : **Serveur → joueur**
- Numéro : 427
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_142793ED0`
- Vtable IDA : `0x14640B528`
- Lit et écrit ses données : `sub_142770690`
- Cheat Engine : `Project76Profile.exe+2793ED0`

## Données transportées

- `ClientAction`
- `m_delayMs`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
