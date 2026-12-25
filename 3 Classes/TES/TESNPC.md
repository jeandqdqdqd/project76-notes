---
type: "classe"
role: "Fiche d'un PNJ ou d'une créature (le modèle, pas le personnage présent dans le monde)"
parent: "TESActorBase"
structure: "Oui"
categorie: "TES"
vtable: "0x14603A298"
---
# TESNPC

Système : [[Fiches du jeu]] · Catégorie : [[Classes - TES]]

Fiche d'un PNJ ou d'une créature (le modèle, pas le personnage présent dans le monde)

- Vtable IDA : `0x14603A298`
- Vtable Cheat Engine : `Project76Profile.exe+603A298`
- Fonctions dans la vtable : environ 137
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[TESActorBase]]
- Tous les parents : [[TESActorBase]], [[TESBoundAnimObject]], [[TESBoundObject]], [[TESObject]], [[TESForm]], [[BaseFormComponent]], [[TESActorBaseData]], [[TESContainer]], [[TESSpellList]], [[TESAIForm]], [[TESFullName]], [[ActorValueOwner]], [[BGSDestructibleObjectForm]], [[BGSSkinForm]], [[BGSKeywordForm]], [[IKeywordFormBase]], [[BGSAttackDataForm]], [[BGSPerkRankArray]], [[BGSPropertySheet]], [[TESRaceForm]], [[BGSOverridePackCollection]], [[BGSForcedLocRefType]], [[BGSNativeTerminalForm]], [[BGSInstanceNamingRulesForm]], `BSTEventSink<MenuOpenCloseEvent>`, [[BSTEventDetail.SinkBase|BSTEventDetail::SinkBase]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x90` | Classe | TESActorBaseData | Partie héritée : TESActorBaseData commence ici | Sûr |
| `+0x98` | Bits | Options (flags) |  | Supposé |
| `+0x9E` | UInt16 | Niveau | ACBS+6 | Supposé |
| `+0xA0` | UInt16 | Niveau minimum | ACBS+8 | Supposé |
| `+0xA2` | UInt16 | Niveau maximum |  | Supposé |
| `+0xA6` | Bits | Options reprises du modèle |  | Supposé |
| `+0xD8` | Pointeur | Butin à la mort | TESLevItem | Supposé |
| `+0xE0` | Pointeur | Voix | BGSVoiceType | Sûr |
| `+0xE8` | Pointeur | Modèle de base | TESNPC ou TESLevCharacter | Sûr |
| `+0x120` | Classe | TESContainer | Partie héritée : TESContainer commence ici | Sûr |
| `+0x138` | Classe | TESSpellList | Partie héritée : TESSpellList commence ici | Sûr |
| `+0x148` | Classe | TESAIForm | Partie héritée : TESAIForm commence ici | Sûr |
| `+0x170` | Classe | TESFullName | Partie héritée : TESFullName commence ici | Sûr |
| `+0x178` | Pointeur | Nom affiché | Mène au texte | Supposé |
| `+0x180` | Classe | ActorValueOwner | Partie héritée : ActorValueOwner commence ici | Sûr |
| `+0x188` | Classe | BGSDestructibleObjectForm | Partie héritée : BGSDestructibleObjectForm commence ici | Sûr |
| `+0x1B0` | Classe | BGSSkinForm | Partie héritée : BGSSkinForm commence ici | Sûr |
| `+0x1B8` | Pointeur | Peau | TESObjectARMO | Supposé |
| `+0x1C0` | Classe | BGSKeywordForm | Partie héritée : BGSKeywordForm commence ici | Sûr |
| `+0x1F8` | Classe | BGSAttackDataForm | Partie héritée : BGSAttackDataForm commence ici | Sûr |
| `+0x208` | Classe | BGSPerkRankArray | Partie héritée : BGSPerkRankArray commence ici | Sûr |
| `+0x218` | Classe | BGSPropertySheet | Partie héritée : BGSPropertySheet commence ici | Sûr |
| `+0x228` | Classe | TESRaceForm | Partie héritée : TESRaceForm commence ici | Sûr |
| `+0x230` | Pointeur | Race | TESRace | Sûr |
| `+0x238` | Classe | BGSOverridePackCollection | Partie héritée : BGSOverridePackCollection commence ici | Sûr |
| `+0x270` | Classe | BGSForcedLocRefType | Partie héritée : BGSForcedLocRefType commence ici | Sûr |
| `+0x290` | Classe | BGSNativeTerminalForm | Partie héritée : BGSNativeTerminalForm commence ici | Sûr |
| `+0x2A0` | Classe | BGSInstanceNamingRulesForm | Partie héritée : BGSInstanceNamingRulesForm commence ici | Sûr |
| `+0x300` | Pointeur | Classe de personnage | TESClass | Sûr |
| `+0x310` | Pointeur | Style de combat | TESCombatStyle | Sûr |
| `+0x330` | Float | Taille minimale | 1 = normale | Supposé |
| `+0x334` | Float | Taille maximale | 1 = normale | Supposé |
| `+0x358` | Pointeur | Tenue | BGSOutfit | Sûr |
| `+0x370` | Pointeur | Faction pour les crimes | Mène à TESFaction | Supposé |
| `+0x390` | Pointeur | Courbe | BGSCurveTableForm, rôle inconnu | Supposé |
