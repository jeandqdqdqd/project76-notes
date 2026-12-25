---
type: "classe"
role: "Objet divers (MISC)"
parent: "TESBoundObject"
structure: "Oui"
categorie: "TES"
vtable: "0x145F7E5A8"
---
# TESObjectMISC

Système : [[Fiches du jeu]] · Catégorie : [[Classes - TES]]

Objet divers (MISC)

- Vtable IDA : `0x145F7E5A8`
- Vtable Cheat Engine : `Project76Profile.exe+5F7E5A8`
- Fonctions dans la vtable : environ 133
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[TESBoundObject]]
- Tous les parents : [[TESBoundObject]], [[TESObject]], [[TESForm]], [[BaseFormComponent]], [[TESFullName]], [[BGSCraftingUseSound]], [[BGSModelMaterialSwap]], [[TESModel]], [[TESIcon]], [[TESTexture]], [[TESValueForm]], [[TESWeightForm]], [[BGSDestructibleObjectForm]], [[BGSMessageIcon]], [[BGSPickupPutdownSounds]], [[BGSKeywordForm]], [[IKeywordFormBase]], [[BGSFeaturedItemMessage]]
- Enfants (4) : [[CurrencyObject]], [[TESKey]], [[TESSoulGem]], [[TESUtilityItem]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x90` | Classe | TESFullName | Partie héritée : TESFullName commence ici | Sûr |
| `+0xA0` | Classe | BGSCraftingUseSound | Partie héritée : BGSCraftingUseSound commence ici | Sûr |
| `+0xB0` | Classe | BGSModelMaterialSwap | Partie héritée : BGSModelMaterialSwap commence ici | Sûr |
| `+0xB0` | Classe | TESModel | Partie héritée : TESModel commence ici | Sûr |
| `+0x108` | Classe | TESIcon | Partie héritée : TESIcon commence ici | Sûr |
| `+0x108` | Classe | TESTexture | Partie héritée : TESTexture commence ici | Sûr |
| `+0x118` | Classe | TESValueForm | Partie héritée : TESValueForm commence ici | Sûr |
| `+0x120` | UInt32 | Prix |  | Supposé |
| `+0x128` | Pointeur | Monnaie du prix | CurrencyObject | Sûr |
| `+0x130` | Classe | TESWeightForm | Partie héritée : TESWeightForm commence ici | Sûr |
| `+0x138` | Float | Poids |  | Supposé |
| `+0x140` | Classe | BGSDestructibleObjectForm | Partie héritée : BGSDestructibleObjectForm commence ici | Sûr |
| `+0x168` | Classe | BGSMessageIcon | Partie héritée : BGSMessageIcon commence ici | Sûr |
| `+0x180` | Classe | BGSPickupPutdownSounds | Partie héritée : BGSPickupPutdownSounds commence ici | Sûr |
| `+0x188` | Pointeur | Son : ramasser | BGSSoundDescriptorForm | Sûr |
| `+0x190` | Pointeur | Son : poser | BGSSoundDescriptorForm | Sûr |
| `+0x198` | Classe | BGSKeywordForm | Partie héritée : BGSKeywordForm commence ici | Sûr |
| `+0x1D0` | Classe | BGSFeaturedItemMessage | Partie héritée : BGSFeaturedItemMessage commence ici | Sûr |
