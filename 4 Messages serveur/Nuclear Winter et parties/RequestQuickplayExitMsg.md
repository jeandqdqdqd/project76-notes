---
type: "message"
role: "Demande à quitter la partie rapide"
categorie: "Nuclear Winter et parties"
sens: "Joueur → serveur"
numero: 116
---
# RequestQuickplayExitMsg

Système : [[Événements et modes de jeu]] · Catégorie : [[Messages serveur - Nuclear Winter et parties]]

Demande à quitter la partie rapide.

- Sens : **Joueur → serveur**
- Numéro : 116
- Envoyé par : [[sub_142A2F000]]<br>[[sub_142A4EE00]]
- Envoi appelé par : [[sub_142A2F000]]
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1464094F8`
- Lit et écrit ses données : `sub_142776670`
- Cheat Engine : `Project76Profile.exe+2A2F000`
- Nom trouvé dans le code : `LocalPlayerCharacter::WaitingForQuest`, `LocalPlayerCharacter::WaitingForQuestComplete`, `LocalPlayerCharacter::UpdateQPShuttingDown`

## Données transportées

Aucune donnée nommée

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
