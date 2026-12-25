---
type: "message"
role: "Demande à activer un objet du monde (porte, bouton, conteneur…)"
categorie: "Activer un objet du monde"
sens: "Joueur → serveur"
numero: 254
---
# RequestActivateRefMsg

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Activer un objet du monde]]

Demande à activer un objet du monde (porte, bouton, conteneur…).

- Sens : **Joueur → serveur**
- Numéro : 254
- Envoyé par : [[sub_14278A860]]
- Envoi appelé par : `sub_1411195E0`<br>`sub_141877E00`<br>[[sub_142A37E20]]<br>[[sub_142A39DF0]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1464049D8`
- Lit et écrit ses données : `sub_142775100`
- Cheat Engine : `Project76Profile.exe+278A860`
- Nom trouvé dans le code : `RequestActivateRefMsg::RequestActivateOnServer`

## Données transportées

- `m_choiceIndex`
- `m_forceActivation`
- `m_targetObjectEID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
