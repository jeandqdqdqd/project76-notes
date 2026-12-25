---
type: "message"
role: "Allume ou éteint le Pip-Boy ou sa radio (supposé)"
categorie: "Pip-Boy et radio"
sens: "Serveur → joueur"
numero: 85
---
# UpdatePipboyStatus

Système : [[Interface et Pip-Boy]] · Catégorie : [[Messages serveur - Pip-Boy et radio]]

Allume ou éteint le Pip-Boy ou sa radio (supposé).

- Sens : **Serveur → joueur**
- Numéro : 85
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427B6CF0`
- Vtable IDA : `0x14640F128`
- Lit et écrit ses données : `sub_142779660`
- Cheat Engine : `Project76Profile.exe+27B6CF0`

## Données transportées

- `Enable`
- `PlayOnOffSound`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
