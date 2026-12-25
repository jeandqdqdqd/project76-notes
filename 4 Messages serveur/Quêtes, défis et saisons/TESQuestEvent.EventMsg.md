---
type: "message"
role: "Prévient d'un événement de quête"
categorie: "Quêtes, défis et saisons"
sens: "Serveur → joueur"
numero: 48
aliases: ["TESQuestEvent::EventMsg"]
---
# TESQuestEvent::EventMsg

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Quêtes, défis et saisons]]

Prévient d'un événement de quête.

- Sens : **Serveur → joueur**
- Numéro : 48
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427B2E40`
- Vtable IDA : `0x14645FB28`
- Lit et écrit ses données : `sub_1427B2D20`
- Cheat Engine : `Project76Profile.exe+27B2E40`

## Données transportées

- `TESQuestEvent::Type`
- `arValue`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
