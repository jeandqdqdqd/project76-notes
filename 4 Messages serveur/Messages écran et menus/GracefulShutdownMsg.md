---
type: "message"
role: "Affiche que le serveur va s'arrêter, avec le temps restant"
categorie: "Messages écran et menus"
sens: "Serveur → joueur"
numero: 119
---
# GracefulShutdownMsg

Système : [[Interface et Pip-Boy]] · Catégorie : [[Messages serveur - Messages écran et menus]]

Affiche que le serveur va s'arrêter, avec le temps restant.

- Sens : **Serveur → joueur**
- Numéro : 119
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427920C0`
- Vtable IDA : `0x146451E10`
- Lit et écrit ses données : `sub_142791FB0`
- Cheat Engine : `Project76Profile.exe+27920C0`

## Données transportées

- `countdownSecs`
- `ShutdownReason`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
