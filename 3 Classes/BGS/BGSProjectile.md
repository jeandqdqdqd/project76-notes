---
type: "classe"
role: "Fiche d'un type de projectile (PROJ) : vitesse, gravité, portée"
parent: "TESBoundObject"
structure: "Oui"
categorie: "BGS"
vtable: "0x145F62520"
---
# BGSProjectile

Système : [[Fiches du jeu]] · Catégorie : [[Classes - BGS]]

Fiche d'un type de projectile (PROJ) : vitesse, gravité, portée

- Vtable IDA : `0x145F62520`
- Vtable Cheat Engine : `Project76Profile.exe+5F62520`
- Fonctions dans la vtable : environ 132
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[TESBoundObject]]
- Tous les parents : [[TESBoundObject]], [[TESObject]], [[TESForm]], [[BaseFormComponent]], [[TESFullName]], [[BGSKeywordForm]], [[IKeywordFormBase]], [[TESModel]], [[BGSPreloadable]], [[BGSDestructibleObjectForm]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x90` | Classe | TESFullName | Partie héritée : TESFullName commence ici | Sûr |
| `+0xA0` | Classe | BGSKeywordForm | Partie héritée : BGSKeywordForm commence ici | Sûr |
| `+0xD8` | Classe | TESModel | Partie héritée : TESModel commence ici | Sûr |
| `+0x120` | Classe | BGSPreloadable | Partie héritée : BGSPreloadable commence ici | Sûr |
| `+0x128` | Classe | BGSDestructibleObjectForm | Partie héritée : BGSDestructibleObjectForm commence ici | Sûr |
| `+0x150` | Bits | Options (flags) | 0x800 = traverse peut-être le décor (114 projectiles sur 392 l'ont) | Supposé |
| `+0x152` | UInt16 | Type de projectile | 1 = le plus courant (171 sur 392) | Supposé |
| `+0x154` | Float | Gravité | 0 = va tout droit | Supposé |
| `+0x158` | Float | Vitesse |  | Supposé |
| `+0x15C` | Float | Portée |  | Supposé |
| `+0x160` | Pointeur | Lumière | TESObjectLIGH | Sûr |
| `+0x168` | Pointeur | Lumière du canon | TESObjectLIGH | Supposé |
| `+0x170` | Float | Distance de déclenchement | Explosion près d'une cible | Supposé |
| `+0x174` | Float | Délai avant explosion | En secondes | Supposé |
| `+0x178` | Pointeur | Explosion | BGSExplosion | Sûr |
| `+0x180` | Pointeur | Son en vol | BGSSoundDescriptorForm | Supposé |
| `+0x188` | Float | Durée de la flamme du canon | En secondes | Supposé |
| `+0x18C` | Float | Durée de disparition | En secondes | Supposé |
| `+0x190` | Float | Force de l'impact |  | Supposé |
| `+0x198` | Pointeur | Son du compte à rebours | BGSSoundDescriptorForm | Supposé |
| `+0x1A0` | Pointeur | Son de désactivation | BGSSoundDescriptorForm | Supposé |
| `+0x1A8` | Pointeur | Arme par défaut |  | Supposé |
| `+0x1B0` | Float | Dispersion du cône |  | Supposé |
| `+0x1B8` | Float | Durée de vie | En secondes | Supposé |
| `+0x1BC` | Float | Délai entre deux lancers | En secondes | Supposé |
| `+0x1C0` | Pointeur | Trace laissée | BGSTextureSet | Supposé |
| `+0x1C8` | Pointeur | Couche de collision | BGSCollisionLayer : décide ce que le projectile peut toucher. Piste pour les murs | Sûr |
| `+0x1D0` | Pointeur | Projectile du VATS | Projectile utilisé en VATS à la place de celui-ci | Supposé |
| `+0x1D8` | UInt8 | Fréquence des balles traçantes |  | Supposé |
