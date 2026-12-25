---
type: "message"
role: "Envoie les joueurs bloqués présents"
categorie: "Équipe, amis et voix"
sens: "Joueur → serveur"
numero: 77
---
# SetupBlockLinksMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Équipe, amis et voix]]

Envoie les joueurs bloqués présents.

- Sens : **Joueur → serveur**
- Numéro : 77
- Envoyé par : [[sub_1427094D0]]<br>[[sub_142790A50]]<br>(prépare le message, envoi non suivi)
- Envoi appelé par : `sub_143185A90`<br>[[sub_1431A5EC0]]<br>[[sub_1431A6210]]<br>`sub_14597FB06`<br>… (6 en tout)
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x14640A208`
- Lit et écrit ses données : `sub_142790AF0`
- Cheat Engine : `Project76Profile.exe+2790AF0`

## Données transportées

- `ReportedBlockedEntityIds`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
