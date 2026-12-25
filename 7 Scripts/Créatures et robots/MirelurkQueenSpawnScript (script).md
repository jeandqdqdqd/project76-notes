---
type: "script"
role: "Fait apparaître des petits quand la reine est en combat"
categorie: "Créatures et robots"
code: "Oui"
---
# MirelurkQueenSpawnScript (script)

Système : [[PNJ et IA]] · Catégorie : [[Scripts - Créatures et robots]]

Fait apparaître des petits quand la reine est en combat

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Prime Mirelurk Queen
- Nom interne : `E02A_LvlMirelurkQueen_Prime` (numéro `00553711`)
- Fichier : `papyrus/mirelurkqueenspawnscript.psc`

> This script is to spawn Mirelurk Spawn from the queen while she is in combat

## Fonctions du moteur appelées

[[musictype.Add|Add]], [[scriptobject.CancelTimer|CancelTimer]], `Cast`, [[math.cos|cos]], `Delete`, [[formlist.Find|Find]], [[objectreference.GetAngleZ|GetAngleZ]], [[actor.GetCombatState|GetCombatState]], `GetValue`, [[actor.IsDead|IsDead]], [[objectreference.ModValue|ModValue]], [[objectreference.MoveTo|MoveTo]], [[objectreference.PlaceAtMe|PlaceAtMe]], [[objectreference.PlaceAtNode|PlaceAtNode]], [[objectreference.PlayImpactEffect|PlayImpactEffect]], [[utility.RandomFloat|RandomFloat]], [[utility.RandomInt|RandomInt]], [[scriptobject.RegisterForRemoteEvent|RegisterForRemoteEvent]], `Remove`, `SetValue`, [[math.sin|sin]], [[scriptobject.StartTimer|StartTimer]], [[scriptobject.UnregisterForRemoteEvent|UnregisterForRemoteEvent]], [[utility.Wait|Wait]]
