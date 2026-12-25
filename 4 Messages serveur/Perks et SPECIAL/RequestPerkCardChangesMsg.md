---
type: "message"
role: "Demande à équiper, recycler ou combiner des cartes de perk"
categorie: "Perks et SPECIAL"
sens: "Joueur → serveur"
numero: 284
---
# RequestPerkCardChangesMsg

Système : [[Perks, magie et effets]] · Catégorie : [[Messages serveur - Perks et SPECIAL]]

Demande à équiper, recycler ou combiner des cartes de perk.

- Sens : **Joueur → serveur**
- Numéro : 284
- Envoyé par : [[sub_14278CF20]]
- Envoi appelé par : `sub_142A2CFF0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146406B18`
- Lit et écrit ses données : `sub_142775B20`
- Cheat Engine : `Project76Profile.exe+278CF20`

## Données transportées

- `m_perkCardList`
- `m_perkCardsToScrap`
- `m_perkCardsToCombine`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
