---
type: "message"
role: "Signale l'état de la connexion à Vivox"
categorie: "Équipe, amis et voix"
sens: "Joueur → serveur"
numero: 159
---
# VivoxConnectionReportMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Équipe, amis et voix]]

Signale l'état de la connexion à Vivox.

- Sens : **Joueur → serveur**
- Numéro : 159
- Envoyé par : Non trouvée
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146451D90`
- Lit et écrit ses données : `sub_142790C70`
- Cheat Engine : `Project76Profile.exe+2790C70`

## Données transportées

- `BGSVivoxUtils::VIVOX_CONNECTION_REPORT_STATUS`
- `BGSVivoxUtils::VIVOX_CONNECTION_REPORT_REASON`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
