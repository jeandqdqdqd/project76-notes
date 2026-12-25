---
type: "message"
role: "Affiche un objet gagné ou perdu à l'écran"
categorie: "Objets et inventaire"
sens: "Serveur → joueur"
numero: 150
---
# HUDItemUpdateEventMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Affiche un objet gagné ou perdu à l'écran.

- Sens : **Serveur → joueur**
- Numéro : 150
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278DAE0`
- Vtable IDA : `0x146407A98`
- Lit et écrit ses données : `sub_142770AE0`
- Cheat Engine : `Project76Profile.exe+278DAE0`

## Données transportées

- `FormId`
- `Count`
- `Added`
- `PlaySound`
- `ShowMessage`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
