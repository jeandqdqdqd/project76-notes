---
type: "classe"
role: "Faction (FACT) : sert à savoir qui est ami ou ennemi"
parent: "TESForm"
structure: "Oui"
categorie: "TES"
vtable: "0x1460356C8"
---
# TESFaction

Système : [[Fiches du jeu]] · Catégorie : [[Classes - TES]]

Faction (FACT) : sert à savoir qui est ami ou ennemi

- Vtable IDA : `0x1460356C8`
- Vtable Cheat Engine : `Project76Profile.exe+60356C8`
- Fonctions dans la vtable : environ 90
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[TESForm]]
- Tous les parents : [[TESForm]], [[BaseFormComponent]], [[TESFullName]], [[TESReactionForm]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x28` | Classe | TESFullName | Partie héritée : TESFullName commence ici | Sûr |
| `+0x38` | Classe | TESReactionForm | Partie héritée : TESReactionForm commence ici | Sûr |
| `+0x60` | Bits | Options (flags) |  | Supposé |
| `+0x98` | Bits | Options sur les crimes |  | Supposé |
| `+0xD8` | Pointeur | Coffre du marchand | TESObjectREFR | Sûr |
| `+0xF0` | Pointeur | Monnaie du marchand | CurrencyObject | Sûr |
