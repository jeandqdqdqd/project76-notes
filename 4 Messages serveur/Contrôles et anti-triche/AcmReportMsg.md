---
type: "message"
role: "Envoie un rapport de contrôle (supposé)"
categorie: "Contrôles et anti-triche"
sens: "Joueur → serveur"
numero: 410
---
# AcmReportMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Contrôles et anti-triche]]

Envoie un rapport de contrôle (supposé).

- Sens : **Joueur → serveur**
- Numéro : 410
- Envoyé par : Non trouvée
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14640B6E8`
- Lit et écrit ses données : `sub_14276D300`
- Cheat Engine : `Project76Profile.exe+276D300`

## Données transportées

- `m_id`
- `m_flags`
- `m_ext`
- `m_messageSize`
- `pmessage`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
