---
type: "message"
role: "Téléporte le joueur vers un objet du monde"
categorie: "Téléportation et voyage"
sens: "Serveur → joueur"
numero: 104
aliases: ["Transporting::ForceTeleportToREFRMsg"]
---
# Transporting::ForceTeleportToREFRMsg

Système : [[Déplacements et téléportation]] · Catégorie : [[Messages serveur - Téléportation et voyage]]

Téléporte le joueur vers un objet du monde.

- Sens : **Serveur → joueur**
- Numéro : 104
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427E7580`
- Vtable IDA : `0x146410438`
- Lit et écrit ses données : `sub_1427E72C0`
- Cheat Engine : `Project76Profile.exe+27E7580`

## Données transportées

- `TargetFormID`
- `TargetFallbackPos.x`
- `TargetFallbackPos.y`
- `TargetFallbackPos.z`
- `CellFormID`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
