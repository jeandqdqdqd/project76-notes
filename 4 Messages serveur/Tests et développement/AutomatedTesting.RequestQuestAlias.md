---
type: "message"
role: "Demande l'objet lié à un alias de quête"
categorie: "Tests et développement"
sens: "Joueur → serveur"
numero: 239
aliases: ["AutomatedTesting::RequestQuestAlias"]
---
# AutomatedTesting::RequestQuestAlias

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Tests et développement]]

Demande l'objet lié à un alias de quête.

- Sens : **Joueur → serveur**
- Numéro : 239
- Envoyé par : [[sub_142708B00]]<br>(prépare le message, envoi non suivi)
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146410FE8`
- Lit et écrit ses données : `sub_142776470`
- Cheat Engine : `Project76Profile.exe+2776470`

## Données transportées

- `uiqid`
- `uicolIndex`
- `aliasName`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
