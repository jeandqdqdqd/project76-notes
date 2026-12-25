---
type: "message"
role: "Envoie le point choisi sur la carte de ciblage"
categorie: "Carte et repères"
sens: "Joueur → serveur"
numero: 51
---
# OnTargetingMapDoneMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Carte et repères]]

Envoie le point choisi sur la carte de ciblage.

- Sens : **Joueur → serveur**
- Numéro : 51
- Envoyé par : [[sub_142380250]]<br>[[sub_142380E40]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14633DE98`
- Lit et écrit ses données : `sub_1427B36F0`
- Cheat Engine : `Project76Profile.exe+2380250`
- Nom trouvé dans le code : `MapMenu::ProcessMessage`

## Données transportées

- `_DesiredMovePt.x`
- `_DesiredMovePt.y`
- `arValue`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
