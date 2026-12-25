---
type: "classe"
role: "Les caractéristiques d'une arme précise, après modification"
parent: "TBO_InstanceData"
structure: "Oui"
categorie: "TES"
vtable: "0x145F888E0"
aliases: ["TESObjectWEAP::InstanceData"]
---
# TESObjectWEAP::InstanceData

Système : [[Fiches du jeu]] · Catégorie : [[Classes - TES]]

Les caractéristiques d'une arme précise, après modification.

- Vtable IDA : `0x145F888E0`
- Vtable Cheat Engine : `Project76Profile.exe+5F888E0`
- Fonctions dans la vtable : environ 30
- Sûreté de l’explication : D'après le nom

## Famille

- Parent : [[TBO_InstanceData]]
- Tous les parents : [[TBO_InstanceData]], `BSIntrusiveRefCounted`
- Enfants (1) : [[TESObjectWEAP.Data|TESObjectWEAP::Data]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x0` | Pointeur | Vtable |  | Sûr |
| `+0x8` | Classe | BSIntrusiveRefCounted | Partie héritée : BSIntrusiveRefCounted commence ici | Sûr |
| `+0x88` | Pointeur | Modèle de visée | Mène à BGSAimModel (dispersion et recul) | Sûr |
| `+0xD4` | Float | Vitesse de rechargement | 1 = normale | Sûr |
| `+0xDC` | Float | Cadence | 1 = normale | Sûr |
| `+0xE8` | Float | Portée minimale | Distance à partir de laquelle les dégâts baissent | Sûr |
| `+0xEC` | Float | Portée maximale |  | Sûr |
| `+0x108` | Float | Poids |  | Sûr |
| `+0x110` | Float | Coût en PA | Points d'action en VATS | Sûr |
| `+0x138` | Bits | Options (flags) | 0x8000 = tir automatique | Sûr |
| `+0x158` | UInt16 | Taille du chargeur |  | Sûr |
| `+0x15A` | UInt16 | Dégâts de base |  | Sûr |
