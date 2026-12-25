---
type: "classe"
role: "Un objet placé dans le monde : position, rotation, taille. Parent des personnages"
parent: "TESForm"
structure: "Oui"
categorie: "TES"
vtable: "0x145FADE20"
---
# TESObjectREFR

Système : [[Fiches du jeu]] · Catégorie : [[Classes - TES]]

Un objet placé dans le monde : position, rotation, taille. Parent des personnages

- Vtable IDA : `0x145FADE20`
- Vtable Cheat Engine : `Project76Profile.exe+5FADE20`
- Fonctions dans la vtable : environ 265
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[TESForm]]
- Tous les parents : [[TESForm]], [[BaseFormComponent]], [[BSHandleRefObject]], [[NiRefObject]], [[IAnimationGraphManagerHolder]], [[IKeywordFormBase]], [[ActorValueOwner]], `BSCountedInstance<TESObjectREFR>`
- Enfants (4) : [[Actor]], [[Explosion]], [[Hazard]], [[Projectile]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x28` | Classe | BSHandleRefObject | Partie héritée : BSHandleRefObject commence ici | Sûr |
| `+0x40` | Classe | IAnimationGraphManagerHolder | Partie héritée : IAnimationGraphManagerHolder commence ici | Sûr |
| `+0x50` | Classe | ActorValueOwner | Partie héritée : ActorValueOwner commence ici | Sûr |
| `+0x60` | Float | Rotation X | Inclinaison, en radians | Sûr |
| `+0x64` | Float | Rotation Y | Inclinaison, en radians | Sûr |
| `+0x68` | Float | Rotation Z | Direction du regard, en radians | Sûr |
| `+0x70` | Float | Position X | Est / ouest | Sûr |
| `+0x74` | Float | Position Y | Nord / sud | Sûr |
| `+0x78` | Float | Position Z | Hauteur | Sûr |
| `+0x80` | Pointeur | Inventaire | Mène à BGSInventoryList | Sûr |
| `+0xA8` | Pointeur | Cellule | Mène à TESObjectCELL : le morceau du monde où il se trouve | Sûr |
| `+0xB0` | Pointeur | Corps 3D | Vide si l'objet n'a pas de modèle chargé | Sûr |
| `+0xB8` | Pointeur | Fiche de base | Pour un personnage, mène à TESNPC | Sûr |
