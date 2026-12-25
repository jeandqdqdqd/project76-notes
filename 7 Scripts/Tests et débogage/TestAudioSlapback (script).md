---
type: "script"
role: "Test : écho des tirs du joueur"
categorie: "Tests et débogage"
code: "Oui"
---
# TestAudioSlapback (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Tests et débogage]]

Test : écho des tirs du joueur

- Contient du code : **Oui**
- Certitude : note du développeur
- Fichier : `papyrus/testaudioslapback.psc`

> Plays audio from an activator when the player fires a weapon. Uses "WeaponFire" animation event as the trigger and keywords as conditions.

## Fonctions du moteur appelées

[[actor.GetEquippedWeapon|GetEquippedWeapon]], [[game.GetLocalPlayer|GetLocalPlayer]], `HasKeyword`, [[sound.PlayAndWait|PlayAndWait]], [[objectreference.PlayAnimation|PlayAnimation]], [[scriptobject.RegisterForAnimationEvent|RegisterForAnimationEvent]], [[scriptobject.UnregisterForAllEvents|UnregisterForAllEvents]]
