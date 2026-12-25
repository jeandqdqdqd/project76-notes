---
type: "script"
role: "Reverrouille l'objet quand il se décharge"
categorie: "Modèles réutilisables"
code: "Non"
---
# DefaultLockRefOnUnload (script)

Système : [[Scripts et moteur]] · Catégorie : [[Scripts - Modèles réutilisables]]

Reverrouille l'objet quand il se décharge

- Contient du code : **Non**
- Certitude : note du développeur
- Quête ou objet lié : Security System Terminal
- Nom interne : `EN01_CredentialConsole` (numéro `002B5500`)
- Fichier : `papyrus/defaultlockrefonunload.psc`

> Relocks an object reference on unload. Takes an optional keyword that can be added via an alias to make sure it doesn't happen while someone's still using it for a section of the quest. Ref must be locked in editor for this script to work. Script also has a function to attempt to get the object to relock sooner than an unload - StartLockTimer()
