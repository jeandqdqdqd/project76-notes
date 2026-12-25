---
type: "classe"
role: "Un projectile en vol"
parent: "TESObjectREFR"
structure: "Oui"
categorie: "Personnages et objets placés"
vtable: "0x1464FAE50"
---
# Projectile

Système : [[PNJ et IA]] · Catégorie : [[Classes - Personnages et objets placés]]

Un projectile en vol

- Vtable IDA : `0x1464FAE50`
- Vtable Cheat Engine : `Project76Profile.exe+64FAE50`
- Fonctions dans la vtable : environ 303
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[TESObjectREFR]]
- Tous les parents : [[TESObjectREFR]], [[TESForm]], [[BaseFormComponent]], [[BSHandleRefObject]], [[NiRefObject]], [[IAnimationGraphManagerHolder]], [[IKeywordFormBase]], [[ActorValueOwner]], `BSCountedInstance<TESObjectREFR>`
- Enfants (6) : [[BarrierProjectile]], [[BeamProjectile]], [[ConeProjectile]], [[FlameProjectile]], [[GrenadeProjectile]], [[MissileProjectile]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x28` | Classe | BSHandleRefObject | Partie héritée : BSHandleRefObject commence ici | Sûr |
| `+0x40` | Classe | IAnimationGraphManagerHolder | Partie héritée : IAnimationGraphManagerHolder commence ici | Sûr |
| `+0x50` | Classe | ActorValueOwner | Partie héritée : ActorValueOwner commence ici | Sûr |
| `+0xB8` | Pointeur | Fiche du projectile | Mène à BGSProjectile. Lu dans sub\_142B76C30 et sub\_142B78730 | Sûr |
| `+0x248` | Bits | État du tir | Options internes pendant le vol. Lu dans sub\_142B76C30 | Supposé |
