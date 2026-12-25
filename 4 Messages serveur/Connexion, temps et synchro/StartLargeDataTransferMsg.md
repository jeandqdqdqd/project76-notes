---
type: "message"
role: "Annonce l'envoi d'une grosse donnée"
categorie: "Connexion, temps et synchro"
sens: "Serveur → joueur"
numero: 54
---
# StartLargeDataTransferMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Connexion, temps et synchro]]

Annonce l'envoi d'une grosse donnée.

- Sens : **Serveur → joueur**
- Numéro : 54
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278E6B0`
- Vtable IDA : `0x146408CD8`
- Lit et écrit ses données : `sub_142778320`
- Cheat Engine : `Project76Profile.exe+278E6B0`

## Données transportées

- `TotalSize`
- `BatchCount`
- `LargeDataStreaming::TransferType`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]], `DataMessageMixin`
