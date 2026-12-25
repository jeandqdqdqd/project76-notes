---
type: "structure"
---
# Ligne d'inventaire

Système : [[Fiches du jeu]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x0` | Pointeur | Objet | Mène à la fiche, par exemple TESObjectWEAP | Sûr |
| `+0x8` | Pointeur | Valeurs propres | Pour une arme, mène à ses données (TESObjectWEAP::InstanceData) | Sûr |
| `+0x10` | Pointeur | Début des piles | Chaque pile fait 16 octets | Sûr |
| `+0x18` | Pointeur | Fin des piles |  | Sûr |
| `+0x28` | Bits | Équipé | Différent de 0 sur les 3 premiers bits = équipé | Sûr |
