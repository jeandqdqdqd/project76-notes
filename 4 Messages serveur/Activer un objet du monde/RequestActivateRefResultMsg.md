---
type: "message"
role: "Dit si l'objet a été activé"
categorie: "Activer un objet du monde"
sens: "Serveur → joueur"
numero: 376
---
# RequestActivateRefResultMsg

Système : [[Terminaux, portes et activation]] · Catégorie : [[Messages serveur - Activer un objet du monde]]

Dit si l'objet a été activé.

- Sens : **Serveur → joueur**
- Numéro : 376
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278AD90`
- Vtable IDA : `0x146404C40`
- Lit et écrit ses données : `sub_142775300`
- Cheat Engine : `Project76Profile.exe+278AD90`

## Données transportées

- `m_targetObjectEID`
- `TESForm::ActivationResult`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
