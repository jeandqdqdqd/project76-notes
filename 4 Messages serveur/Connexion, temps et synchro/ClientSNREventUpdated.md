---
type: "message"
role: "Envoie une mesure de réactivité du serveur"
categorie: "Connexion, temps et synchro"
sens: "Joueur → serveur"
numero: 278
---
# ClientSNREventUpdated

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Connexion, temps et synchro]]

Envoie une mesure de réactivité du serveur.

- Sens : **Joueur → serveur**
- Numéro : 278
- Envoyé par : [[sub_142A4BFE0]]<br>[[sub_142A7C3A0]]
- Envoi appelé par : [[sub_142A2F000]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14640D368`
- Lit et écrit ses données : `sub_142799A10`
- Cheat Engine : `Project76Profile.exe+2A4BFE0`

## Données transportées

- `ServerResponsiveness`
- `BIEventManager::ServerSNREventType`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
