---
type: "classe"
role: "Fiche d'une arme (WEAP) : dégâts, portée, cadence"
parent: "TESBoundObject"
structure: "Oui"
categorie: "TES"
vtable: "0x145F88B40"
---
# TESObjectWEAP

Système : [[Fiches du jeu]] · Catégorie : [[Classes - TES]]

Fiche d'une arme (WEAP) : dégâts, portée, cadence

- Vtable IDA : `0x145F88B40`
- Vtable Cheat Engine : `Project76Profile.exe+5F88B40`
- Fonctions dans la vtable : environ 132
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[TESBoundObject]]
- Tous les parents : [[TESBoundObject]], [[TESObject]], [[TESForm]], [[BaseFormComponent]], [[TESFullName]], [[BGSModelMaterialSwap]], [[TESModel]], [[TESIcon]], [[TESTexture]], [[TESEnchantableForm]], [[BGSDestructibleObjectForm]], [[BGSEquipType]], [[BGSPreloadable]], [[BGSMessageIcon]], [[BGSPickupPutdownSounds]], [[BGSBlockBashData]], [[BGSKeywordForm]], [[IKeywordFormBase]], [[TESDescription]], [[BGSInstanceNamingRulesForm]], [[EligibleLevelsComponent]], [[BGSItemBreakageSound]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x60` | Pointeur | Transformation d'aperçu | BGSTransform | Supposé |
| `+0x90` | Classe | TESFullName | Partie héritée : TESFullName commence ici | Sûr |
| `+0x98` | Pointeur | Nom affiché | Mène au texte | Supposé |
| `+0xA0` | Classe | BGSModelMaterialSwap | Partie héritée : BGSModelMaterialSwap commence ici | Sûr |
| `+0xA0` | Classe | TESModel | Partie héritée : TESModel commence ici | Sûr |
| `+0xF8` | Classe | TESIcon | Partie héritée : TESIcon commence ici | Sûr |
| `+0xF8` | Classe | TESTexture | Partie héritée : TESTexture commence ici | Sûr |
| `+0x108` | Classe | TESEnchantableForm | Partie héritée : TESEnchantableForm commence ici | Sûr |
| `+0x110` | Pointeur | Enchantement | EnchantmentItem | Sûr |
| `+0x120` | Classe | BGSDestructibleObjectForm | Partie héritée : BGSDestructibleObjectForm commence ici | Sûr |
| `+0x148` | Classe | BGSEquipType | Partie héritée : BGSEquipType commence ici | Sûr |
| `+0x150` | Pointeur | Emplacement d'équipement | BGSEquipSlot | Sûr |
| `+0x158` | Classe | BGSPreloadable | Partie héritée : BGSPreloadable commence ici | Sûr |
| `+0x160` | Classe | BGSMessageIcon | Partie héritée : BGSMessageIcon commence ici | Sûr |
| `+0x178` | Classe | BGSPickupPutdownSounds | Partie héritée : BGSPickupPutdownSounds commence ici | Sûr |
| `+0x180` | Pointeur | Son : ramasser | BGSSoundDescriptorForm | Sûr |
| `+0x188` | Pointeur | Son : poser | BGSSoundDescriptorForm | Sûr |
| `+0x190` | Classe | BGSBlockBashData | Partie héritée : BGSBlockBashData commence ici | Sûr |
| `+0x198` | Pointeur | Impacts au corps à corps | BGSImpactDataSet | Supposé |
| `+0x1A0` | Pointeur | Matière au corps à corps | BGSMaterialType | Supposé |
| `+0x1A8` | Classe | BGSKeywordForm | Partie héritée : BGSKeywordForm commence ici | Sûr |
| `+0x1B8` | Pointeur | Début des mots-clés | Liste de BGSKeyword, 8 octets chacun | Sûr |
| `+0x1C0` | Pointeur | Fin des mots-clés |  | Sûr |
| `+0x1E0` | Classe | TESDescription | Partie héritée : TESDescription commence ici | Sûr |
| `+0x1F8` | Classe | BGSInstanceNamingRulesForm | Partie héritée : BGSInstanceNamingRulesForm commence ici | Sûr |
| `+0x200` | Pointeur | Règles de nom | BGSInstanceNamingRules | Sûr |
| `+0x208` | Classe | EligibleLevelsComponent | Partie héritée : EligibleLevelsComponent commence ici | Sûr |
| `+0x220` | Classe | BGSItemBreakageSound | Partie héritée : BGSItemBreakageSound commence ici | Sûr |
| `+0x228` | Pointeur | Son : arme cassée | BGSSoundDescriptorForm | Sûr |
| `+0x230` | Pointeur | Nom interne (EditorID) | Le texte est à +0x18 de l'adresse pointée | Sûr |
| `+0x238` | Pointeur | Début des données | Ajoute 0x238 aux décalages de InstanceData | Sûr |
| `+0x248` | Pointeur | Son : attaque | BGSSoundDescriptorForm | Sûr |
| `+0x250` | Pointeur | Son : armement (grenades et mines) | BGSSoundDescriptorForm | Supposé |
| `+0x260` | Pointeur | Son : tir à vide | Exemple : WPNRifleFireDry | Sûr |
| `+0x268` | Pointeur | Son : arme en main, en boucle | BGSSoundDescriptorForm | Sûr |
| `+0x270` | Pointeur | Son : sortir l'arme | BGSSoundDescriptorForm | Sûr |
| `+0x278` | Pointeur | Son : ranger l'arme | Exemple : WPNEquipDown | Sûr |
| `+0x280` | Pointeur | Son : sortir l'arme vite | BGSSoundDescriptorForm | Sûr |
| `+0x290` | Pointeur | Impacts | BGSImpactDataSet | Sûr |
| `+0x298` | Pointeur | Munitions données aux PNJ | TESLevItem | Supposé |
| `+0x2A0` | Pointeur | Munition | Mène à TESAmmo | Supposé |
| `+0x2A8` | Pointeur | Emplacement d'équipement (copie) | BGSEquipSlot | Sûr |
| `+0x2B0` | Pointeur | Effet du coup critique | SpellItem | Supposé |
| `+0x2C0` | Pointeur | Modèle de visée | BGSAimModel : dispersion et recul | Sûr |
| `+0x2C8` | Pointeur | Aide à la visée | BGSAimAssistModel | Sûr |
| `+0x2D0` | Pointeur | Zoom | BGSZoomData | Sûr |
| `+0x2D8` | Pointeur | Bloc RGW3 | Rôle inconnu, valeurs à partir de +8 | Supposé |
| `+0x2F8` | Pointeur | Dégâts par type | Liste, 16 octets par ligne | Sûr |
| `+0x308` | Float | Durée de l'animation de tir | En secondes | Supposé |
| `+0x30C` | Float | Vitesse de rechargement |  | Sûr |
| `+0x310` | Float | Inconnu | Presque toujours 0 | Supposé |
| `+0x314` | Float | Cadence |  | Sûr |
| `+0x318` | Float | Allonge | Portée au corps à corps | Supposé |
| `+0x320` | Float | Portée minimale |  | Sûr |
| `+0x324` | Float | Portée maximale |  | Sûr |
| `+0x328` | Float | Délai entre attaques | Presque toujours 0 | Supposé |
| `+0x32C` | Float | Inconnu | Souvent 0, ou de 0,15 à 1 | Supposé |
| `+0x334` | Float | Dégâts hors portée | Multiplicateur, souvent 0,5 | Supposé |
| `+0x338` | Float | Dégâts secondaires | Coup de crosse | Supposé |
| `+0x33C` | Float | Dégâts critiques | Multiplicateur | Supposé |
| `+0x340` | Float | Poids |  | Sûr |
| `+0x348` | Float | Coût en PA | Souvent 20 | Sûr |
| `+0x360` | UInt32 | Déséquilibre | De 0 à 4 : force avec laquelle la cible est repoussée | Supposé |
| `+0x364` | UInt32 | Prix |  | Supposé |
| `+0x368` | Pointeur | Monnaie du prix | CurrencyObject | Sûr |
| `+0x370` | Bits | Options (flags) | 0x8000 = tir automatique. Liste des options dans Weapon.h | Sûr |
| `+0x374` | UInt32 | Niveau sonore |  | Supposé |
| `+0x378` | UInt32 | Effet à l'impact |  | Supposé |
| `+0x390` | UInt16 | Taille du chargeur |  | Sûr |
| `+0x392` | UInt16 | Dégâts de base |  | Sûr |
| `+0x399` | UInt8 | Type d'animation | 9 = le plus courant (arme à feu) | Supposé |
| `+0x3C8` | Pointeur | Modification intégrée | BGSMod::Attachment::Mod | Supposé |
| `+0x3D8` | Pointeur | Courbe des dégâts | BGSCurveTableForm, exemple : CT\_Weapon\_HandMadeGunDMG | Sûr |
| `+0x3E0` | Pointeur | Courbe de solidité minimale | BGSCurveTableForm | Sûr |
| `+0x3E8` | Pointeur | Courbe de solidité maximale | BGSCurveTableForm | Sûr |
| `+0x3F0` | Pointeur | Courbe : usure selon les dégâts | BGSCurveTableForm | Sûr |
| `+0x3F8` | Pointeur | Courbe : dégâts secondaires | BGSCurveTableForm | Sûr |
