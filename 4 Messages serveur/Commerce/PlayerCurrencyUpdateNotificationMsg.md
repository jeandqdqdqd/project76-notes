---
type: "message"
role: "Affiche un gain ou une perte de monnaie"
categorie: "Commerce"
sens: "Serveur → joueur"
numero: 314
---
# PlayerCurrencyUpdateNotificationMsg

Système : [[Commerce et boutique]] · Catégorie : [[Messages serveur - Commerce]]

Affiche un gain ou une perte de monnaie.

- Sens : **Serveur → joueur**
- Numéro : 314
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_142790100`
- Vtable IDA : `0x146409F08`
- Lit et écrit ses données : `sub_14278FCD0`
- Cheat Engine : `Project76Profile.exe+2790100`

## Données transportées

- `numUpdates`
- `Updates[iUpdate].iCurrencyAdded`
- `Updates[iUpdate].iOldCurrencyAmount`
- `Updates[iUpdate].iReason`
- `Updates[iUpdate].uiReasonData`
- `Updates[iUpdate].bSilent`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
