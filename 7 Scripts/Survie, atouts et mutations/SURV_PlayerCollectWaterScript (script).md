---
type: "script"
role: "Prévient quand le joueur récolte de l'eau"
categorie: "Survie, atouts et mutations"
code: "Oui"
---
# SURV\_PlayerCollectWaterScript (script)

Système : [[Joueur]] · Catégorie : [[Scripts - Survie, atouts et mutations]]

Prévient quand le joueur récolte de l'eau

- Contient du code : **Oui**
- Certitude : note du développeur
- Nom interne : `Player` (numéro `00000007`)
- Fichier : `papyrus/surv_playercollectwaterscript.psc`

> Sends custom event: PlayerCollectedWater akArgs\[0\] = SourceRef ;ObjectReference - where the water came from akArgs\[1\] = SourceType ;Int - type of source: iSourceType\_Furniture = 1, iSourceType\_Activator = 2, iSourcetype\_World = 3 akArgs\[2\] = WaterPotion ;Potion - the water object collected akArgs\[3\] = removedItem ;Form - the thing removed from player's inventory when collecting (Water Filter, etc.)

## Fonctions du moteur appelées

`Play`
