---
type: "message"
role: "Demande à poser un plan de construction"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 135
aliases: ["Blueprints::PlaceBlueprintMessage"]
---
# Blueprints::PlaceBlueprintMessage

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à poser un plan de construction.

- Sens : **Joueur → serveur**
- Numéro : 135
- Envoyé par : [[sub_1426EB270]]
- Envoi appelé par : `sub_141C6FE30`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1463F2AC0`
- Lit et écrit ses données : `sub_1426EACC0`
- Cheat Engine : `Project76Profile.exe+26EB270`

## Données transportées

- `BlueprintID`
- `Scale`
- `ZRotation`
- `Position.x`
- `Position.y`
- `Position.z`
- `bIsInstanced`
- `ClientReferenceFormID`
- `WorldSpaceFormID`
- `ParentCellFormID`
- `TemplateFormID`
- `WorkshopID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
