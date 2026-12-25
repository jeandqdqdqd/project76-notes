---
type: "classe"
role: "Un objet à consommer : chem, nourriture, boisson (ALCH)"
parent: "MagicItem"
structure: "Oui"
categorie: "Autres fiches du jeu"
vtable: "0x145E78830"
---
# AlchemyItem

Système : [[Fiches du jeu]] · Catégorie : [[Classes - Autres fiches du jeu]]

Un objet à consommer : chem, nourriture, boisson (ALCH).

- Vtable IDA : `0x145E78830`
- Vtable Cheat Engine : `Project76Profile.exe+5E78830`
- Fonctions dans la vtable : environ 161
- Sûreté de l’explication : D'après le nom

## Famille

- Parent : [[MagicItem]]
- Tous les parents : [[MagicItem]], [[TESBoundObject]], [[TESObject]], [[TESForm]], [[BaseFormComponent]], [[TESFullName]], [[BGSKeywordForm]], [[IKeywordFormBase]], [[BGSModelMaterialSwap]], [[TESModel]], [[TESIcon]], [[TESTexture]], [[BGSMessageIcon]], [[TESWeightForm]], [[BGSEquipType]], [[BGSDestructibleObjectForm]], [[BGSPickupPutdownSounds]], [[BGSCraftingUseSound]], [[TESDescription]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x90` | Classe | TESFullName | Partie héritée : TESFullName commence ici | Sûr |
| `+0xA0` | Classe | BGSKeywordForm | Partie héritée : BGSKeywordForm commence ici | Sûr |
| `+0x118` | Classe | BGSModelMaterialSwap | Partie héritée : BGSModelMaterialSwap commence ici | Sûr |
| `+0x118` | Classe | TESModel | Partie héritée : TESModel commence ici | Sûr |
| `+0x170` | Classe | TESIcon | Partie héritée : TESIcon commence ici | Sûr |
| `+0x170` | Classe | TESTexture | Partie héritée : TESTexture commence ici | Sûr |
| `+0x180` | Classe | BGSMessageIcon | Partie héritée : BGSMessageIcon commence ici | Sûr |
| `+0x198` | Classe | TESWeightForm | Partie héritée : TESWeightForm commence ici | Sûr |
| `+0x1A0` | Float | Poids |  | Supposé |
| `+0x1A8` | Classe | BGSEquipType | Partie héritée : BGSEquipType commence ici | Sûr |
| `+0x1B8` | Classe | BGSDestructibleObjectForm | Partie héritée : BGSDestructibleObjectForm commence ici | Sûr |
| `+0x1E0` | Classe | BGSPickupPutdownSounds | Partie héritée : BGSPickupPutdownSounds commence ici | Sûr |
| `+0x1E8` | Pointeur | Son : ramasser | BGSSoundDescriptorForm | Sûr |
| `+0x1F0` | Pointeur | Son : poser | BGSSoundDescriptorForm | Sûr |
| `+0x1F8` | Classe | BGSCraftingUseSound | Partie héritée : BGSCraftingUseSound commence ici | Sûr |
| `+0x208` | Classe | TESDescription | Partie héritée : TESDescription commence ici | Sûr |
| `+0x228` | UInt32 | Prix |  | Supposé |
| `+0x22C` | Bits | Options (flags) |  | Supposé |
| `+0x230` | Pointeur | Dépendance | SpellItem | Supposé |
| `+0x238` | Float | Risque de dépendance | 0,05 = 5 % | Supposé |
| `+0x240` | Pointeur | Son de consommation | BGSSoundDescriptorForm | Sûr |
| `+0x258` | Pointeur | Autre consommable lié | Mène à AlchemyItem | Supposé |
