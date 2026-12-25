---
type: "classe"
role: "Précision et recul d'une arme (AMDL)"
parent: "TESForm"
structure: "Oui"
categorie: "BGS"
vtable: "0x145F52FD8"
---
# BGSAimModel

Système : [[Fiches du jeu]] · Catégorie : [[Classes - BGS]]

Précision et recul d'une arme (AMDL)

- Vtable IDA : `0x145F52FD8`
- Vtable Cheat Engine : `Project76Profile.exe+5F52FD8`
- Fonctions dans la vtable : environ 90
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[TESForm]]
- Tous les parents : [[TESForm]], [[BaseFormComponent]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x28` | Float | Dispersion minimale | 0 = tir parfaitement droit | Supposé |
| `+0x2C` | Float | Dispersion maximale |  | Supposé |
| `+0x30` | Float | Dispersion ajoutée | Sans doute à chaque tir | Supposé |
| `+0x48` | Float | Recul (première valeur) | 0 = pas de recul | Supposé |
| `+0x4C` | Float | Recul (deuxième valeur) | 0 = pas de recul | Supposé |
