---
type: "script"
role: "Envoie un message d'urgence aux joueurs de la quête"
categorie: "Modèles réutilisables"
code: "Oui"
---
# DefaultQuestEmergencyBroadcastScript (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Envoie un message d'urgence aux joueurs de la quête

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Event: Protest March
- Nom interne : `TW006` (numéro `0000418B`)
- Fichier : `papyrus/defaultquestemergencybroadcastscript.psc`

> sends an emergency broadcast when players are added to the quest and/or stage is set and/or SendMessage() is called. Function SendEBSMessage(int StageOrMessageID) StageOrMessageID and message data are defined in EBSData array on this script.
