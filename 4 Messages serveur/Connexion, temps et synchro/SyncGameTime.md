---
type: "message"
role: "Règle l'heure du jeu"
categorie: "Connexion, temps et synchro"
sens: "Serveur → joueur"
numero: 37
---
# SyncGameTime

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Connexion, temps et synchro]]

Règle l'heure du jeu.

- Sens : **Serveur → joueur**
- Numéro : 37
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278E9A0`
- Vtable IDA : `0x146409080`
- Lit et écrit ses données : `sub_142778B10`
- Cheat Engine : `Project76Profile.exe+278E9A0`

## Données transportées

- `Hour`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
