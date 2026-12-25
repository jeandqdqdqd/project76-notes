---
type: "message"
role: "Demande à ouvrir un distributeur de joueur"
categorie: "Commerce"
sens: "Joueur → serveur"
numero: 260
aliases: ["SecureTradingCampVending::RequestPlayerVendingBegin"]
---
# SecureTradingCampVending::RequestPlayerVendingBegin

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Demande à ouvrir un distributeur de joueur.

- Sens : **Joueur → serveur**
- Numéro : 260
- Envoyé par : [[sub_14121F7B0]]<br>[[sub_141E5BD30]]
- Envoi appelé par : [[sub_14121F7B0]]<br>`sub_142608CE0`<br>`sub_1429C58C0`<br>[[sub_142A3A5C0]]<br>… (5 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145FAEDA0`
- Lit et écrit ses données : `sub_141260030`
- Cheat Engine : `Project76Profile.exe+121F7B0`
- Nom trouvé dans le code : `TESObjectREFR::ActivateRef`, `TESObjectREFR::DoActivateRef`

## Données transportées

- `VendingMachineId`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
