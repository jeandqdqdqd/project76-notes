---
type: "message"
role: "Envoie les choix de suivi automatique des quêtes"
categorie: "Quêtes, défis et saisons"
sens: "Joueur → serveur"
numero: 275
---
# PlayerQuestAutoTrackMsg

Système : [[Quêtes et dialogues]] · Catégorie : [[Messages serveur - Quêtes, défis et saisons]]

Envoie les choix de suivi automatique des quêtes.

- Sens : **Joueur → serveur**
- Numéro : 275
- Envoyé par : [[sub_142A475B0]]<br>[[sub_142A48920]]
- Envoi appelé par : [[sub_1420BB090]]<br>[[sub_142787E50]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1464095F8`
- Lit et écrit ses données : `sub_1427728E0`
- Cheat Engine : `Project76Profile.exe+2A475B0`
- Nom trouvé dans le code : `LocalPlayerCharacter::OnNetworkBaselinesComplete::RunScript`

## Données transportées

- `MainQuests`
- `SideQuests`
- `MiscQuests`
- `EventQuests`
- `OtherQuests`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
