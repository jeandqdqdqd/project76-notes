---
type: "script"
role: "Applique la mutation du jour dans les opérations quotidiennes"
categorie: "Opérations quotidiennes"
code: "Non"
aliases: ["DailyOps_All:DailyMutation (script)"]
---
# DailyOps\_All:DailyMutation (script)

Système : [[Événements et modes de jeu]] · Catégorie : [[Scripts - Opérations quotidiennes]]

Applique la mutation du jour dans les opérations quotidiennes

- Contient du code : **Non**
- Certitude : note du développeur
- Quête ou objet lié : [[Uplink|Uplink: ()]]
- Nom interne : `DailyOps_Mode01_Quest` (numéro `005A77D4`)
- Fichier : `papyrus/dailyops_all/dailymutation.psc`

> Module script for all DailyOps modes. Handles the setup of the daily mutation and applying that mutation to each enemy. Instructions for use: 1. Add this script to a Daily Ops Quest alongside its Master script 2. Auto-fill the properties 3. In the Master script, 3a. OnInit, Cast this script from the quest 3b. After casting, call SetupDailyMutation() to intialize the mutation 3c. When each enemy spawns, call ApplyDailyMutation() and pass in each enemy See DailyOps\_Mode02:Master as an example
