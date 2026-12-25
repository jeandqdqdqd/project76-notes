---
type: "message"
role: "Applique tout de suite un effet, comme un soin"
categorie: "Combat et VATS"
sens: "Serveur → joueur"
numero: 294
---
# AddInstantEffectMessage

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Combat et VATS]]

Applique tout de suite un effet, comme un soin.

- Sens : **Serveur → joueur**
- Numéro : 294
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_1427A9F20`
- Vtable IDA : `0x1463FEEB0`
- Lit et écrit ses données : `sub_1427A9B60`
- Cheat Engine : `Project76Profile.exe+27A9F20`

## Données transportées

- `EntityID`
- `SourceSpellID`
- `EffectItemIndex`
- `MagicSystem::CastingSource`
- `CasterID`
- `Source`
- `handleId`
- `fMagnitude`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
