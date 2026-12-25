---
type: "message"
role: "Dit si le joueur peut activer l'objet"
categorie: "Activer un objet du monde"
sens: "Serveur → joueur"
numero: 280
---
# EvaluatePlayerActivationResultMsg

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Activer un objet du monde]]

Dit si le joueur peut activer l'objet.

- Sens : **Serveur → joueur**
- Numéro : 280
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278A710`
- Vtable IDA : `0x1464047F8`
- Lit et écrit ses données : `sub_142770520`
- Cheat Engine : `Project76Profile.exe+278A710`

## Données transportées

- `m_targetObjectEID`
- `TESForm::ActivationResult`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
