---
type: "message"
role: "Prévient qu'une recette est apprise"
categorie: "Fabrication et recettes"
sens: "Serveur → joueur"
numero: 182
---
# SyncLearnedRecipesMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Fabrication et recettes]]

Prévient qu'une recette est apprise.

- Sens : **Serveur → joueur**
- Numéro : 182
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427A9690`
- Vtable IDA : `0x1463FEB30`
- Lit et écrit ses données : `sub_142778BF0`
- Cheat Engine : `Project76Profile.exe+27A9690`

## Données transportées

- `m_LearnedRecipeID`
- `ShowNotification`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
