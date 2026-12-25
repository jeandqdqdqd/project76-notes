---
type: "message"
role: "Lance une commande de test de connexion chez le joueur"
categorie: "Tests et développement"
sens: "Serveur → joueur"
numero: 138
---
# DebugConnectionClientCommandMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Tests et développement]]

Lance une commande de test de connexion chez le joueur.

- Sens : **Serveur → joueur**
- Numéro : 138
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278BC10` (presque vide)
- Vtable IDA : `0x1464050C8`
- Lit et écrit ses données : `sub_14278BAE0`
- Cheat Engine : `Project76Profile.exe+278BC10`

## Données transportées

- `m_commandType`
- `m_serverPort`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
