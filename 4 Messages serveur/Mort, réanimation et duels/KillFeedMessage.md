---
type: "message"
role: "Affiche qui a tué qui"
categorie: "Mort, réanimation et duels"
sens: "Serveur → joueur"
numero: 270
---
# KillFeedMessage

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Mort, réanimation et duels]]

Affiche qui a tué qui.

- Sens : **Serveur → joueur**
- Numéro : 270
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_142794930`
- Vtable IDA : `0x14640BC78`
- Lit et écrit ses données : `sub_142794810`
- Cheat Engine : `Project76Profile.exe+2794930`

## Données transportées

- `m_victimEID`
- `m_killerEID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
