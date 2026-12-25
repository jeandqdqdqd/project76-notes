---
type: "message"
role: "Affiche un message d'aide"
categorie: "Messages écran et menus"
sens: "Serveur → joueur"
numero: 19
aliases: ["MessageBoxNetwork::DisplayHelpMessageOnClient"]
---
# MessageBoxNetwork::DisplayHelpMessageOnClient

Système : [[Interface et Pip-Boy]] · Catégorie : [[Messages serveur - Messages écran et menus]]

Affiche un message d'aide.

- Sens : **Serveur → joueur**
- Numéro : 19
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1426EE650`
- Vtable IDA : `0x1463F6668`
- Lit et écrit ses données : `sub_1426EE2E0`
- Cheat Engine : `Project76Profile.exe+26EE650`

## Données transportées

- `sEventName`
- `sContextMenu`
- `MessageFormID`
- `uiDurationInSeconds`
- `uiIntervalInSeconds`
- `uiMaxTimesShown`
- `iRelativePriority`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
