---
type: "classe"
role: "Fiche d'une munition (AMMO)"
parent: "TESBoundObject"
structure: "Oui"
categorie: "TES"
vtable: "0x145F6B420"
---
# TESAmmo

Système : [[Fiches du jeu]] · Catégorie : [[Classes - TES]]

Fiche d'une munition (AMMO)

- Vtable IDA : `0x145F6B420`
- Vtable Cheat Engine : `Project76Profile.exe+5F6B420`
- Fonctions dans la vtable : environ 132
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[TESBoundObject]]
- Tous les parents : [[TESBoundObject]], [[TESObject]], [[TESForm]], [[BaseFormComponent]], [[TESFullName]], [[BGSModelMaterialSwap]], [[TESModel]], [[TESIcon]], [[TESTexture]], [[BGSMessageIcon]], [[TESValueForm]], [[BGSDestructibleObjectForm]], [[BGSPickupPutdownSounds]], [[TESDescription]], [[BGSKeywordForm]], [[IKeywordFormBase]], [[TESWeightForm]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x90` | Classe | TESFullName | Partie héritée : TESFullName commence ici | Sûr |
| `+0x98` | Pointeur | Nom affiché | Mène au texte | Supposé |
| `+0xA0` | Classe | BGSModelMaterialSwap | Partie héritée : BGSModelMaterialSwap commence ici | Sûr |
| `+0xA0` | Classe | TESModel | Partie héritée : TESModel commence ici | Sûr |
| `+0xF8` | Classe | TESIcon | Partie héritée : TESIcon commence ici | Sûr |
| `+0xF8` | Classe | TESTexture | Partie héritée : TESTexture commence ici | Sûr |
| `+0x108` | Classe | BGSMessageIcon | Partie héritée : BGSMessageIcon commence ici | Sûr |
| `+0x120` | Classe | TESValueForm | Partie héritée : TESValueForm commence ici | Sûr |
| `+0x128` | UInt32 | Prix |  | Sûr |
| `+0x130` | Pointeur | Monnaie du prix | CurrencyObject | Sûr |
| `+0x138` | Classe | BGSDestructibleObjectForm | Partie héritée : BGSDestructibleObjectForm commence ici | Sûr |
| `+0x160` | Classe | BGSPickupPutdownSounds | Partie héritée : BGSPickupPutdownSounds commence ici | Sûr |
| `+0x168` | Pointeur | Son : ramasser | BGSSoundDescriptorForm | Sûr |
| `+0x170` | Pointeur | Son : poser | BGSSoundDescriptorForm | Sûr |
| `+0x178` | Classe | TESDescription | Partie héritée : TESDescription commence ici | Sûr |
| `+0x190` | Classe | BGSKeywordForm | Partie héritée : BGSKeywordForm commence ici | Sûr |
| `+0x1C8` | Classe | TESWeightForm | Partie héritée : TESWeightForm commence ici | Sûr |
| `+0x1D0` | Float | Poids |  | Sûr |
| `+0x1D8` | Pointeur | Projectile | Mène à BGSProjectile | Sûr |
| `+0x1E4` | Bits | Options (flags) |  | Supposé |
