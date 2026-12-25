---
type: "message"
role: "Affiche l'emote d'un joueur"
categorie: "Emotes et compagnons"
sens: "Serveur → joueur"
numero: 369
---
# PlayerEmoteUIEventToClient

Système : [[Joueur]] · Catégorie : [[Messages serveur - Emotes et compagnons]]

Affiche l'emote d'un joueur.

- Sens : **Serveur → joueur**
- Numéro : 369
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278C360`
- Vtable IDA : `0x146405788`
- Lit et écrit ses données : `sub_1427724F0`
- Cheat Engine : `Project76Profile.exe+278C360`

## Données transportées

- `EmotePlayerID`
- `EmoteFormID`
- `EmoteMod`
- `IgnoreDuration`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
