---
type: "message"
role: "Signale des dégâts sur un objet destructible"
categorie: "Combat et VATS"
sens: "Joueur → serveur"
numero: 205
---
# RequestDamageDestructibleObject

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Combat et VATS]]

Signale des dégâts sur un objet destructible.

- Sens : **Joueur → serveur**
- Numéro : 205
- Envoyé par : [[sub_141AFDCC0]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1461E2BF0`
- Lit et écrit ses données : `sub_141B01210`
- Cheat Engine : `Project76Profile.exe+1AFDCC0`
- Nom trouvé dans le code : `LocalPlayerCharacter::PreNetUpdate`

## Données transportées

Aucune donnée nommée

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
