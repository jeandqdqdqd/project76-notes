---
type: "script"
role: "Fait tourner un objet"
categorie: "Lieux"
code: "Oui"
---
# LC101RotationScript (script)

Système : [[Monde et lieux]] · Catégorie : [[Scripts - Lieux]]

Fait tourner un objet

- Contient du code : **Oui**
- Certitude : note du développeur
- Nom interne : `LC101PictureFrame01ACTIVATOR` (numéro `0001C347`)
- Fichier : `papyrus/lc101rotationscript.psc`

> Handles the rotation of the object the script is placed on. Once the RotationAngle property is updated the reference should rotate.

## Fonctions du moteur appelées

[[objectreference.getLinkedRef|getLinkedRef]], `Play`, [[objectreference.PlayAnimation|PlayAnimation]], [[utility.RandomFloat|RandomFloat]], [[objectreference.SetAnimationVariableFloat|SetAnimationVariableFloat]], [[sound.SetInstanceVolume|SetInstanceVolume]], [[objectreference.SetMotionType|SetMotionType]], [[utility.Wait|Wait]]
