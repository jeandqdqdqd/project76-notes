---
type: "message"
role: "Demande à se déconnecter"
categorie: "Connexion, temps et synchro"
sens: "Joueur → serveur"
numero: 344
---
# DisconnectClientRequestMessage

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Connexion, temps et synchro]]

Demande à se déconnecter.

- Sens : **Joueur → serveur**
- Numéro : 344
- Envoyé par : [[sub_141F95BF0]]
- Envoi appelé par : `sub_141E26450`<br>`sub_141F96410`<br>`sub_141F96530`<br>`sub_141F9B100`<br>… (8 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1462A2AC8`
- Lit et écrit ses données : `sub_141FA26E0`
- Cheat Engine : `Project76Profile.exe+1F95BF0`
- Nom trouvé dans le code : `HubDataModel::RequestDisconnect`

## Données transportées

Aucune donnée nommée

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
