---
type: "classe"
role: "Inventaire d'un objet ou d'un personnage"
parent: "modèle C++"
structure: "Oui"
categorie: "BGS"
vtable: "0x145ED2D38"
---
# BGSInventoryList

Système : [[Fiches du jeu]] · Catégorie : [[Classes - BGS]]

Inventaire d'un objet ou d'un personnage

- Vtable IDA : `0x145ED2D38`
- Vtable Cheat Engine : `Project76Profile.exe+5ED2D38`
- Fonctions dans la vtable : environ 1
- Sûreté de l’explication : Écrit à la main

## Famille

- Pas de parent connu
- Tous les parents : [[BSTEventDetail.SourceBase|BSTEventDetail::SourceBase]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x60` | Pointeur | Début de la liste | Première ligne d'inventaire | Sûr |
| `+0x68` | Pointeur | Fin de la liste | Chaque ligne fait 0x38 octets | Sûr |
