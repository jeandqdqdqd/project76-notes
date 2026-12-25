---
type: "message"
role: "Demande les textes à remplacer dans des noms d'objets"
categorie: "Activer un objet du monde"
sens: "Joueur → serveur"
numero: 108
---
# RequestTextReplacementDataMsg

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Activer un objet du monde]]

Demande les textes à remplacer dans des noms d'objets.

- Sens : **Joueur → serveur**
- Numéro : 108
- Envoyé par : [[sub_140C7ABD0]]<br>[[sub_140C7D230]]<br>[[sub_140C82480]]<br>[[sub_140C83630]]<br>(prépare le message, envoi non suivi)
- Envoi appelé par : `sub_140C52AA0`<br>`sub_140C53A90`<br>`sub_140C820B0`<br>[[sub_140C82480]]<br>… (7 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145EA7580`
- Lit et écrit ses données : `sub_14278F030`
- Cheat Engine : `Project76Profile.exe+278F030`

## Données transportées

- `numRequests`
- `EntityID`
- `ServerHandle`
- `entityID`
- `serverHandleID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
