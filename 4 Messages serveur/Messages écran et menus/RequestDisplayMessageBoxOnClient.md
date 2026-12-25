---
type: "message"
role: "Affiche une boîte de message avec des boutons"
categorie: "Messages écran et menus"
sens: "Serveur → joueur"
numero: 113
---
# RequestDisplayMessageBoxOnClient

Système : [[Interface et Pip-Boy]] · Catégorie : [[Messages serveur - Messages écran et menus]]

Affiche une boîte de message avec des boutons.

- Sens : **Serveur → joueur**
- Numéro : 113
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : [[sub_1426ED920]]
- Vtable IDA : `0x1463F6548`
- Lit et écrit ses données : `sub_1426ED5F0`
- Cheat Engine : `Project76Profile.exe+26ED920`

## Données transportées

- `MessageFormID`
- `QuestFormID`
- `QuestInstanceID`
- `TextTags`
- `SubstituteArgs`
- `ReplacementFormIDArgs`
- `MessageBoxButtons`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
