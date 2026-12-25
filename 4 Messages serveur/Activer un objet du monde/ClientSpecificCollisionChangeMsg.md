---
type: "message"
role: "Active ou coupe la collision d'un objet pour ce joueur"
categorie: "Activer un objet du monde"
sens: "Serveur → joueur"
numero: 249
---
# ClientSpecificCollisionChangeMsg

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Activer un objet du monde]]

Active ou coupe la collision d'un objet pour ce joueur.

- Sens : **Serveur → joueur**
- Numéro : 249
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278A650`
- Vtable IDA : `0x146404638`
- Lit et écrit ses données : `sub_14276EBF0`
- Cheat Engine : `Project76Profile.exe+278A650`

## Données transportées

- `EntityID`
- `DisableCollision`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
