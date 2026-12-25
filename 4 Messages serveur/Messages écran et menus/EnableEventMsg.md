---
type: "message"
role: "Permet ou bloque une commande du joueur dans une couche"
categorie: "Messages écran et menus"
sens: "Serveur → joueur"
numero: 324
---
# EnableEventMsg

Système : [[Interface et Pip-Boy]] · Catégorie : [[Messages serveur - Messages écran et menus]]

Permet ou bloque une commande du joueur dans une couche.

- Sens : **Serveur → joueur**
- Numéro : 324
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278DDB0`
- Vtable IDA : `0x146408318`
- Lit et écrit ses données : `sub_142770120`
- Cheat Engine : `Project76Profile.exe+278DDB0`

## Données transportées

- `m_serverID`
- `m_eventType`
- `m_eventFlags`
- `m_enable`
- `m_senderID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
