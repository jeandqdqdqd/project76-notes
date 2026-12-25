---
type: "message"
role: "Affiche les dégâts faits à une cible"
categorie: "Combat et VATS"
sens: "Serveur → joueur"
numero: 12
---
# HUDShowHitIndicatorMsg

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Combat et VATS]]

Affiche les dégâts faits à une cible.

- Sens : **Serveur → joueur**
- Numéro : 12
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278DB60`
- Vtable IDA : `0x146407DE8`
- Lit et écrit ses données : `sub_142770E10`
- Cheat Engine : `Project76Profile.exe+278DB60`

## Données transportées

- `m_targetID`
- `m_healthDamage`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
