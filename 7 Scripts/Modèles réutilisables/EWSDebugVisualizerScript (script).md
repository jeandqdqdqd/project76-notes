---
type: "script"
role: "Test : montre les points d'apparition des ennemis"
categorie: "Modèles réutilisables"
code: "Oui"
---
# EWSDebugVisualizerScript (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Test : montre les points d'apparition des ennemis

- Contient du code : **Oui**
- Certitude : note du développeur
- Nom interne : `EWSDebugVisualizationHelper` (numéro `0039E763`)
- Fichier : `papyrus/ewsdebugvisualizerscript.psc`

> This Script exists to help with turning on Spawning Visualization on clients The EWSDebugVisualizerHelper is placed and interacted with by the EncounterWaveParentScript if the ShowSpawningDebugDisplay Property is set to true on the calling quest instance NOTE: This REQUIRES debug scripts IE: non-release mode & locally compiled scripts

## Fonctions du moteur appelées

[[musictype.Add|Add]], [[formlist.Find|Find]], [[game.GetLocalPlayer|GetLocalPlayer]], `Remove`
