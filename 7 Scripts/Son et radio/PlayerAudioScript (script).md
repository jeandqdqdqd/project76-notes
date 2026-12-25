---
type: "script"
role: "Baisse certains sons quand une grosse arme tire"
categorie: "Son et radio"
code: "Oui"
---
# PlayerAudioScript (script)

Système : [[Son et voix]] · Catégorie : [[Scripts - Son et radio]]

Baisse certains sons quand une grosse arme tire

- Contient du code : **Oui**
- Certitude : note du développeur
- Nom interne : `Player` (numéro `00000007`)
- Fichier : `papyrus/playeraudioscript.psc`

> Currently only handles the Ducking of a specific Sound Category if this player, or nearby players, fire certain weapons.

## Fonctions du moteur appelées

[[formlist.Find|Find]], [[objectreference.GetDistance|GetDistance]], [[actor.GetEquippedWeapon|GetEquippedWeapon]], [[game.GetLocalPlayer|GetLocalPlayer]], `HasKeyword`, [[soundcategory.Mute|Mute]], [[utility.RandomFloat|RandomFloat]], [[scriptobject.RegisterForAnimationEvent|RegisterForAnimationEvent]], [[scriptobject.StartTimer|StartTimer]], [[soundcategory.UnMute|UnMute]], [[utility.Wait|Wait]]
