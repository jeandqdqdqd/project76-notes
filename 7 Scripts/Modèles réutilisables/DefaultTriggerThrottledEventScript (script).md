---
type: "script"
role: "Zone qui lance un événement, mais pas trop souvent"
categorie: "Modèles réutilisables"
code: "Non"
---
# DefaultTriggerThrottledEventScript (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Zone qui lance un événement, mais pas trop souvent

- Contient du code : **Non**
- Certitude : note du développeur
- Nom interne : `76ExitEventTriggerEncounterWave` (numéro `003ABF88`)
- Fichier : `papyrus/defaulttriggerthrottledeventscript.psc`

> This script lives on a Trigger Volume to allow designers to easily have a trigger that starts an event quest This is throttled so that only one can be active and can optionally restart the event After the running version has ended and a cooldown timer on the trigger has finished It is HIGHLY recommended that you use NEW base activators to filter the trigger events
