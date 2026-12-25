---
type: "message"
role: "Demande à lancer une commande de console sur le serveur"
categorie: "Tests et développement"
sens: "Joueur → serveur"
numero: 258
---
# RequestConsoleCommandMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Tests et développement]]

Demande à lancer une commande de console sur le serveur.

- Sens : **Joueur → serveur**
- Numéro : 258
- Envoyé par : [[sub_14278B320]]<br>[[sub_14279E760]]
- Envoi appelé par : `sub_140AE4D10`<br>`sub_140AE91C0`<br>`sub_140AEEFA0`<br>`sub_140AEF200`<br>… (49 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146404F28`
- Lit et écrit ses données : `sub_142775510`
- Cheat Engine : `Project76Profile.exe+278B320`

## Données transportées

- `m_command`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
