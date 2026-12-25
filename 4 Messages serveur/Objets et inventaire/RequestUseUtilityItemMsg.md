---
type: "message"
role: "Demande à utiliser un objet utilitaire sur une cible"
categorie: "Objets et inventaire"
sens: "Joueur → serveur"
numero: 209
---
# RequestUseUtilityItemMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Demande à utiliser un objet utilitaire sur une cible.

- Sens : **Joueur → serveur**
- Numéro : 209
- Envoyé par : [[sub_142795040]]
- Envoi appelé par : `sub_142A49BE0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14640BCF8`
- Lit et écrit ses données : `sub_142794F30`
- Cheat Engine : `Project76Profile.exe+2795040`

## Données transportées

- `hUtilityItemHandle`
- `Target`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
