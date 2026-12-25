---
type: "script"
role: "Ajoute atouts, sorts, objets ou effets à un personnage"
categorie: "Anciennes extensions (DLC)"
code: "Oui"
aliases: ["DLC01:DLC01_AddFormsEffectScript (script)"]
---
# DLC01:DLC01\_AddFormsEffectScript (script)

Système : [[Quêtes et dialogues]] · Catégorie : [[Scripts - Anciennes extensions (DLC)]]

Ajoute atouts, sorts, objets ou effets à un personnage

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : EnchBot\_MTR04\_ProtectronHeadDamageVFXEffect
- Nom interne : `EnchBot_MTR04_ProtectronHeadDamageVFXEffect` (numéro `00435464`)
- Fichier : `papyrus/dlc01/dlc01_addformseffectscript.psc`

> A (very) general ActiveMagicEffect script that adds Perks, Spells, VisualEffects, Items, or Actor Values to an actor, and removes them when the effect ends.

## Fonctions du moteur appelées

[[objectreference.AddItem|AddItem]], [[actor.AddPerk|AddPerk]], [[actor.AddSpell|AddSpell]], `GetValue`, `Play`, [[objectreference.RemoveItem|RemoveItem]], [[actor.RemovePerk|RemovePerk]], [[actor.RemoveSpell|RemoveSpell]], `SetValue`, `Stop`
