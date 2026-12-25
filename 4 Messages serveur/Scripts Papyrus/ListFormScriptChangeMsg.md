---
type: "message"
role: "Ajoute ou retire un élément d'une liste du jeu"
categorie: "Scripts Papyrus"
sens: "Serveur → joueur"
numero: 306
---
# ListFormScriptChangeMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Scripts Papyrus]]

Ajoute ou retire un élément d'une liste du jeu.

- Sens : **Serveur → joueur**
- Numéro : 306
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427B80F0`
- Vtable IDA : `0x145FD9D88`
- Lit et écrit ses données : `sub_141316710`
- Cheat Engine : `Project76Profile.exe+27B80F0`

## Données transportées

- `ListID`
- `ChangeFormID`
- `BGSListForm::TYPE`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
