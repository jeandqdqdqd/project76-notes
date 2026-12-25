---
type: "message"
role: "Envoie le bouton choisi dans une boîte de message"
categorie: "Messages écran et menus"
sens: "Joueur → serveur"
numero: 264
---
# RequestButtonPressOnServer

Système : [[Interface et Pip-Boy]] · Catégorie : [[Messages serveur - Messages écran et menus]]

Envoie le bouton choisi dans une boîte de message.

- Sens : **Joueur → serveur**
- Numéro : 264
- Envoyé par : [[sub_1426EE060]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1463F65C8`
- Lit et écrit ses données : `sub_1426EDE90`
- Cheat Engine : `Project76Profile.exe+26EE060`
- Nom trouvé dans le code : `MessageBoxNetwork::ScriptMessageBoxCallback`

## Données transportées

- `uiButtonPressed`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
