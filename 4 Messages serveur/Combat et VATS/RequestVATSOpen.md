---
type: "message"
role: "Demande à ouvrir le VATS"
categorie: "Combat et VATS"
sens: "Joueur → serveur"
numero: 192
---
# RequestVATSOpen

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Combat et VATS]]

Demande à ouvrir le VATS.

- Sens : **Joueur → serveur**
- Numéro : 192
- Envoyé par : [[sub_142413B90]]<br>[[sub_1424141E0]]
- Envoi appelé par : [[sub_142412D50]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14635AEA8`
- Lit et écrit ses données : `sub_1424264F0`
- Cheat Engine : `Project76Profile.exe+2413B90`
- Nom trouvé dans le code : `VATSMenu::OpenMenu`, `VATSMenu::StaticUpdate`

## Données transportées

Aucune donnée nommée

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
