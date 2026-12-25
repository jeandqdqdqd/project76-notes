---
type: "message"
role: "Transporte des mesures de la connexion"
categorie: "Connexion, temps et synchro"
sens: "Joueur → serveur"
numero: 381
---
# idNetNetworkDiagnostics

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Connexion, temps et synchro]]

Transporte des mesures de la connexion.

- Sens : **Joueur → serveur**
- Numéro : 381
- Envoyé par : [[sub_142793D20]]
- Envoi appelé par : [[sub_140ACA770]]<br>`sub_140ACA980`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14640B130`
- Lit et écrit ses données : `sub_142779FC0`
- Cheat Engine : `Project76Profile.exe+2793D20`

## Données transportées

- `m_targetBandwidth`
- `m_compressionErrorCodes`
- `m_targetInboundRMICount`
- `m_targetOutboundRMICount`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
