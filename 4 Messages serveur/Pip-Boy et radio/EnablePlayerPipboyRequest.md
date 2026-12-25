---
type: "message"
role: "Demande à activer ou couper le Pip-Boy"
categorie: "Pip-Boy et radio"
sens: "Joueur → serveur"
numero: 181
---
# EnablePlayerPipboyRequest

Système : [[Interface et Pip-Boy]] · Catégorie : [[Messages serveur - Pip-Boy et radio]]

Demande à activer ou couper le Pip-Boy.

- Sens : **Joueur → serveur**
- Numéro : 181
- Envoyé par : [[sub_1425CE350]]<br>[[sub_1425CE830]]
- Envoi appelé par : `sub_1423C5A80`<br>`sub_1425CE700`<br>[[sub_1427B6C70]]<br>`sub_142A466E0`<br>… (8 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14639AA58`
- Lit et écrit ses données : `sub_1425D4100`
- Cheat Engine : `Project76Profile.exe+25CE350`

## Données transportées

- `Enable`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
