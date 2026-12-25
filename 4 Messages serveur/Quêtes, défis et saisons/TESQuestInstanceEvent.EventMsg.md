---
type: "message"
role: "Prévient d'un événement sur une quête en cours"
categorie: "Quêtes, défis et saisons"
sens: "Serveur → joueur"
numero: 401
aliases: ["TESQuestInstanceEvent::EventMsg"]
---
# TESQuestInstanceEvent::EventMsg

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Quêtes, défis et saisons]]

Prévient d'un événement sur une quête en cours.

- Sens : **Serveur → joueur**
- Numéro : 401
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427B2850`
- Vtable IDA : `0x1463D8E20`
- Lit et écrit ses données : `sub_1427B2740`
- Cheat Engine : `Project76Profile.exe+27B2850`

## Données transportées

- `TESQuestInstanceEvent::Type`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
