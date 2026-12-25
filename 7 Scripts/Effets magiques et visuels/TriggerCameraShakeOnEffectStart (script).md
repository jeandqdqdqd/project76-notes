---
type: "script"
role: "Fait trembler la caméra du joueur touché"
categorie: "Effets magiques et visuels"
code: "Oui"
---
# TriggerCameraShakeOnEffectStart (script)

Système : [[Perks, magie et effets]] · Catégorie : [[Scripts - Effets magiques et visuels]]

Fait trembler la caméra du joueur touché

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Camera Shake Effect - Intense
- Nom interne : `E06_CameraShakeSpellEffectIntense` (numéro `005A7644`)
- Fichier : `papyrus/triggercamerashakeoneffectstart.psc`

> Shake the camera for the player when this spell effect is applied to them Spell Megnitude = Magnitude of shake (NOTE: Camera Shake Magnitude is clamped between 0 and 1. Anything greater than 1 will be set to 1.) Spell Duration = Duration of shake

## Fonctions du moteur appelées

[[objectreference.IsLocalPlayer|IsLocalPlayer]], `Play`, [[player.ShakeCamera|ShakeCamera]]
