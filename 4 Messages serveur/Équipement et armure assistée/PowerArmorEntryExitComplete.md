---
type: "message"
role: "Prévient que l'entrée ou la sortie de l'armure assistée est finie"
categorie: "Équipement et armure assistée"
sens: "Joueur → serveur"
numero: 201
---
# PowerArmorEntryExitComplete

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Équipement et armure assistée]]

Prévient que l'entrée ou la sortie de l'armure assistée est finie.

- Sens : **Joueur → serveur**
- Numéro : 201
- Envoyé par : [[sub_141B257E0]]<br>[[sub_141B2B270]]
- Envoi appelé par : `sub_141B289B0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1461EA1F0`
- Lit et écrit ses données : `sub_14278D820`
- Cheat Engine : `Project76Profile.exe+1B257E0`

## Données transportées

- `PowerArmor::ArmorState`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
