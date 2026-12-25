---
type: "script"
role: "Utilise un stimpak tout seul quand la vie est basse"
categorie: "Survie, atouts et mutations"
code: "Oui"
---
# UseStimpakEffectScript (script)

Système : [[Joueur]] · Catégorie : [[Scripts - Survie, atouts et mutations]]

Utilise un stimpak tout seul quand la vie est basse

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Born Survivor Script
- Nom interne : `AbPerkBornSurvivor_ScriptEffect` (numéro `0034A89A`)
- Fichier : `papyrus/usestimpakeffectscript.psc`

> Effect script to automatically use a stimpak when you reach low health.

## Fonctions du moteur appelées

[[utility.GetCurrentRealTime|GetCurrentRealTime]], [[objectreference.GetItemCount|GetItemCount]], `GetValue`, [[objectreference.IsLocalPlayer|IsLocalPlayer]], `SetValue`, [[game.ShowPerkVaultBoyOnHUD|ShowPerkVaultBoyOnHUD]], [[scriptobject.StartTimer|StartTimer]]
