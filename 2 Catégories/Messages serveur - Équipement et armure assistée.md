---
type: "catégorie"
elements: 14
---
# Messages serveur - Équipement et armure assistée

Système : [[Combat et armes]]

14 éléments.

- [[RequestEquipItemsMsg]] : Demande à équiper un ou plusieurs objets (Joueur → serveur)
- [[RequestUnequipItemsMsg]] : Demande à retirer un ou plusieurs objets équipés (Joueur → serveur)
- [[ForceUnequipItemMsg]] : Oblige le jeu à retirer un objet équipé (Serveur → joueur)
- [[CommitLoadoutMsg]] : Valide l'équipement choisi (Joueur → serveur)
- [[ServerFailToAutoEquipDueToPowerArmorMessage]] : Prévient que l'objet n'a pas été équipé à cause de l'armure assistée (Serveur → joueur)
- [[RequestReloadWeapon]] : Demande à recharger l'arme (Joueur → serveur)
- [[RequestOpenPowerArmorChassis]] : Demande à poser un châssis d'armure assistée (Joueur → serveur)
- [[RequestUsePowerArmorBeacon]] : Demande à utiliser une balise d'armure assistée (Joueur → serveur)
- [[RequestPowerArmorModMenuEquipState]] : Demande à équiper ou retirer une pièce dans le menu de l'armure assistée (Joueur → serveur)
- [[PowerArmorEntryExitComplete]] : Prévient que l'entrée ou la sortie de l'armure assistée est finie (Joueur → serveur)
- [[PowerArmorRequestExitOnServer]] : Demande à sortir de l'armure assistée (Joueur → serveur)
- [[PowerArmorRequestExitResult]] : Dit si la sortie de l'armure assistée est acceptée (Serveur → joueur)
- [[PowerArmorRequestBatteryTransfer]] : Demande à mettre un réacteur à fusion dans l'armure assistée (Joueur → serveur)
- [[PowerArmorBatteryTransferResult]] : Dit si le réacteur à fusion a bien été mis (Serveur → joueur)
