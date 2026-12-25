---
type: "classe"
role: "Explosion (EXPL)"
parent: "TESBoundObject"
structure: "Oui"
categorie: "BGS"
vtable: "0x145F580B0"
---
# BGSExplosion

Système : [[Fiches du jeu]] · Catégorie : [[Classes - BGS]]

Explosion (EXPL)

- Vtable IDA : `0x145F580B0`
- Vtable Cheat Engine : `Project76Profile.exe+5F580B0`
- Fonctions dans la vtable : environ 132
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[TESBoundObject]]
- Tous les parents : [[TESBoundObject]], [[TESObject]], [[TESForm]], [[BaseFormComponent]], [[TESFullName]], [[TESModel]], [[TESEnchantableForm]], [[BGSPreloadable]], [[TESImageSpaceModifiableForm]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x90` | Classe | TESFullName | Partie héritée : TESFullName commence ici | Sûr |
| `+0xA0` | Classe | TESModel | Partie héritée : TESModel commence ici | Sûr |
| `+0xE8` | Classe | TESEnchantableForm | Partie héritée : TESEnchantableForm commence ici | Sûr |
| `+0xF0` | Pointeur | Enchantement | EnchantmentItem | Sûr |
| `+0x100` | Classe | BGSPreloadable | Partie héritée : BGSPreloadable commence ici | Sûr |
| `+0x108` | Classe | TESImageSpaceModifiableForm | Partie héritée : TESImageSpaceModifiableForm commence ici | Sûr |
| `+0x110` | Pointeur | Effet d'image | TESImageSpaceModifier | Sûr |
| `+0x120` | Pointeur | Lumière | TESObjectLIGH | Sûr |
| `+0x128` | Pointeur | Son | BGSSoundDescriptorForm | Sûr |
| `+0x130` | Pointeur | Deuxième son | BGSSoundDescriptorForm | Sûr |
| `+0x138` | Pointeur | Impacts | BGSImpactDataSet | Sûr |
| `+0x140` | Pointeur | Objet créé | Par exemple un BGSHazard | Supposé |
| `+0x148` | Pointeur | Projectile créé |  | Supposé |
| `+0x150` | Pointeur | Courbe | BGSCurveTableForm, sans doute les dégâts | Supposé |
| `+0x16C` | Float | Force |  | Supposé |
| `+0x170` | Float | Dégâts |  | Supposé |
| `+0x178` | Float | Rayon intérieur |  | Supposé |
| `+0x17C` | Float | Rayon extérieur |  | Supposé |
| `+0x180` | Float | Rayon de l'effet d'image |  | Supposé |
| `+0x184` | Float | Décalage vertical |  | Supposé |
| `+0x188` | Bits | Options (flags) |  | Supposé |
| `+0x18C` | UInt32 | Niveau sonore |  | Supposé |
| `+0x194` | UInt32 | Déséquilibre | De 0 à 4 | Supposé |
