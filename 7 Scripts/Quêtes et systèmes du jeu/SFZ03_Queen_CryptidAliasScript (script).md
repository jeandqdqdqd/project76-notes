---
type: "script"
role: "Retire le boss tué si ce n'est pas un cryptide"
categorie: "Quêtes et systèmes du jeu"
code: "Non"
---
# SFZ03\_Queen\_CryptidAliasScript (script)

Système : [[Quêtes et dialogues]] · Catégorie : [[Scripts - Quêtes et systèmes du jeu]]

Retire le boss tué si ce n'est pas un cryptide

- Contient du code : **Non**
- Certitude : note du développeur
- Quête ou objet lié : [[Daily. Queen of the Hunt|Daily: Queen of the Hunt]]
- Nom interne : `SFZ03_Queen` (numéro `000451FC`)
- Fichier : `papyrus/sfz03_queen_cryptidaliasscript.psc`

> Removes boss from alias once killed if it's not a cryptid. Workaround for 69701. Creates a marker the quest can use to check for an ash/goo pile. Marker is needed since the creature will disable itself and be unable to check against. Calls a function on the quest to set a timer to run checks for a pile.
