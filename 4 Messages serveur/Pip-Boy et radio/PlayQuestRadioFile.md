---
type: "message"
role: "Joue un fichier de radio de quête"
categorie: "Pip-Boy et radio"
sens: "Serveur → joueur"
numero: 92
---
# PlayQuestRadioFile

Système : [[Interface et Pip-Boy]] · Catégorie : [[Messages serveur - Pip-Boy et radio]]

Joue un fichier de radio de quête.

- Sens : **Serveur → joueur**
- Numéro : 92
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427B6C20`
- Vtable IDA : `0x14640E398`
- Lit et écrit ses données : `sub_142771D80`
- Cheat Engine : `Project76Profile.exe+27B6C20`

## Données transportées

- `dirID`
- `fileID`
- `extID`
- `FileStartTime`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
