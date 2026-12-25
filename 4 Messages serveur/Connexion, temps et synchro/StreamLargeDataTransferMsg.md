---
type: "message"
role: "Envoie un morceau de cette donnée"
categorie: "Connexion, temps et synchro"
sens: "Serveur → joueur"
numero: 14
---
# StreamLargeDataTransferMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Connexion, temps et synchro]]

Envoie un morceau de cette donnée.

- Sens : **Serveur → joueur**
- Numéro : 14
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278E840`
- Vtable IDA : `0x146408F58`
- Lit et écrit ses données : `sub_142778890`
- Cheat Engine : `Project76Profile.exe+278E840`

## Données transportées

- `LargeDataStreaming::TransferType`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]], `DataMessageMixin`
