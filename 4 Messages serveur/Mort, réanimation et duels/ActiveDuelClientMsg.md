---
type: "message"
role: "Informe le joueur sur un duel (défi, acceptation, mise)"
categorie: "Mort, réanimation et duels"
sens: "Serveur → joueur"
numero: 1
---
# ActiveDuelClientMsg

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Mort, réanimation et duels]]

Informe le joueur sur un duel (défi, acceptation, mise).

- Sens : **Serveur → joueur**
- Numéro : 1
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1425E2C70`
- Vtable IDA : `0x14640D658`
- Lit et écrit ses données : `sub_1425E20A0`
- Cheat Engine : `Project76Profile.exe+25E2C70`

## Données transportées

- `DuelMessageType`
- `Data.Requesting.RequesterId`
- `Data.Requesting.ChallengedId`
- `Data.Requesting.Ante`
- `Data.Requesting.AnteServerCut`
- `Data.Accepting.RequesterId`
- `Data.Accepting.AccepterId`
- `Data.Ending.RequesterId`
- `Data.Ending.AccepterId`
- `Data.Ending.RequesterScore`
- `Data.Ending.AccepterScore`
- `DuelEndReason`
- `Data.Scoring.RequesterId`
- `Data.Scoring.AccepterId`
- `Data.Scoring.RequesterScore`
- `Data.Scoring.AccepterScore`
- `Data.Scoring.AnteReward`
- `Data.Scoring.BonusReward`
- `Data.Scoring.Comeback`
- `Data.Scoring.AnteServerCut`
- `Data.Scoring.BonusServerCut`
- `Data.Scoring.BountyReward`
- `Data.Challenging.ChallengedId`
- `Data.Challenging.RequesterId`
- `Data.Challenging.Ante`
- `Data.Challenging.AnteServerCut`
- `Data.BountyReward.WantedId`
- `Data.BountyReward.KillerId`
- `Data.BountyReward.BountyReward`
- `Data.Revenge.Revenger`
- `Data.Revenge.Target`
- `Data.Revenge.AnteReward`
- `Data.Revenge.RevengeReward`
- `Data.Revenge.Comeback`

## Famille

- Parent : [[ActiveDuelMessage]]
- Tous les parents : [[ActiveDuelMessage]], [[BaseGameNetworkMessage]]
