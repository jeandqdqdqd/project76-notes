---
type: "classe"
role: "Armure ou vêtement (ARMO)"
parent: "TESBoundObject"
structure: "Oui"
categorie: "TES"
vtable: "0x145F79748"
---
# TESObjectARMO

Système : [[Fiches du jeu]] · Catégorie : [[Classes - TES]]

Armure ou vêtement (ARMO)

- Vtable IDA : `0x145F79748`
- Vtable Cheat Engine : `Project76Profile.exe+5F79748`
- Fonctions dans la vtable : environ 132
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[TESBoundObject]]
- Tous les parents : [[TESBoundObject]], [[TESObject]], [[TESForm]], [[BaseFormComponent]], [[TESFullName]], [[TESRaceForm]], [[TESEnchantableForm]], [[BGSDestructibleObjectForm]], [[BGSPickupPutdownSounds]], [[TESBipedModelForm]], [[BGSEquipType]], [[BGSBipedObjectForm]], [[BGSBlockBashData]], [[BGSKeywordForm]], [[IKeywordFormBase]], [[TESDescription]], [[BGSInstanceNamingRulesForm]], [[EligibleLevelsComponent]], [[BGSItemBreakageSound]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x90` | Classe | TESFullName | Partie héritée : TESFullName commence ici | Sûr |
| `+0xA0` | Classe | TESRaceForm | Partie héritée : TESRaceForm commence ici | Sûr |
| `+0xA8` | Pointeur | Race | TESRace | Sûr |
| `+0xB0` | Classe | TESEnchantableForm | Partie héritée : TESEnchantableForm commence ici | Sûr |
| `+0xB8` | Pointeur | Enchantement | EnchantmentItem | Sûr |
| `+0xC8` | Classe | BGSDestructibleObjectForm | Partie héritée : BGSDestructibleObjectForm commence ici | Sûr |
| `+0xF0` | Classe | BGSPickupPutdownSounds | Partie héritée : BGSPickupPutdownSounds commence ici | Sûr |
| `+0x108` | Classe | TESBipedModelForm | Partie héritée : TESBipedModelForm commence ici | Sûr |
| `+0x210` | Classe | BGSEquipType | Partie héritée : BGSEquipType commence ici | Sûr |
| `+0x220` | Classe | BGSBipedObjectForm | Partie héritée : BGSBipedObjectForm commence ici | Sûr |
| `+0x228` | Bits | Emplacements du corps |  | Supposé |
| `+0x230` | Classe | BGSBlockBashData | Partie héritée : BGSBlockBashData commence ici | Sûr |
| `+0x248` | Classe | BGSKeywordForm | Partie héritée : BGSKeywordForm commence ici | Sûr |
| `+0x280` | Classe | TESDescription | Partie héritée : TESDescription commence ici | Sûr |
| `+0x298` | Classe | BGSInstanceNamingRulesForm | Partie héritée : BGSInstanceNamingRulesForm commence ici | Sûr |
| `+0x2A0` | Pointeur | Règles de nom | BGSInstanceNamingRules | Sûr |
| `+0x2A8` | Classe | EligibleLevelsComponent | Partie héritée : EligibleLevelsComponent commence ici | Sûr |
| `+0x2C0` | Classe | BGSItemBreakageSound | Partie héritée : BGSItemBreakageSound commence ici | Sûr |
| `+0x2C8` | Pointeur | Son : armure cassée | BGSSoundDescriptorForm | Sûr |
| `+0x328` | Float | Poids |  | Supposé |
| `+0x330` | UInt32 | Prix |  | Supposé |
| `+0x338` | Pointeur | Monnaie du prix | CurrencyObject | Sûr |
| `+0x340` | UInt32 | Solidité |  | Supposé |
| `+0x348` | UInt16 | Protection de base |  | Supposé |
