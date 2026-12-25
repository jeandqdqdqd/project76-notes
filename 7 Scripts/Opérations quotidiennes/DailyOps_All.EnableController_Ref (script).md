---
type: "script"
role: "Active ou cache le décor d'un lieu utilisé par les opérations quotidiennes"
categorie: "Opérations quotidiennes"
code: "Non"
aliases: ["DailyOps_All:EnableController_Ref (script)"]
---
# DailyOps\_All:EnableController\_Ref (script)

Système : [[Événements et modes de jeu]] · Catégorie : [[Scripts - Opérations quotidiennes]]

Active ou cache le décor d'un lieu utilisé par les opérations quotidiennes

- Contient du code : **Non**
- Certitude : note du développeur
- Nom interne : `BS02_MQ04_Conscience_EntranceDoorREF` (numéro `005FD5D1`)
- Fichier : `papyrus/dailyops_all/enablecontroller_ref.psc`

> Script used to enable content that exists in a cell used by Daily Ops but must be disabled for Daily Ops and only enabled based on another quest. Instructions for use: 1. Add this script to a refr (or an Enable Marker parented to many refrs). 2. Set the refr to initially disabled. 3. Designate the checks to perform. Based on the checks' results, the refr will be enabled or not. This script prevents the refr from ever being enabled during Daily Ops.
