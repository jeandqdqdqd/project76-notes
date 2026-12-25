---
type: "script"
role: "Lance une quête répétable d'allié avec des lieux et cibles précis"
categorie: "Alliés"
code: "Non"
---
# COMP\_RQ\_SpecificAliasesScript (script)

Système : [[PNJ et IA]] · Catégorie : [[Scripts - Alliés]]

Lance une quête répétable d'allié avec des lieux et cibles précis

- Contient du code : **Non**
- Certitude : note du développeur
- Quête ou objet lié : Beckett: Specific Aliases 006
- Nom interne : `COMP_RQ_Rescue_SpecificAliases_Beckett_006_Pet` (numéro `0058215A`)
- Fichier : `papyrus/comp_rq_specificaliasesscript.psc`

> Script will attempt to start a Companion Radiant Quest and forcefill that quest's aliases based on its own Will call SendStoryEventAndWait Called on keyword = StoryEventKeyword akLoc = Alias\_Location.GetLocation() akRef1 = Alias\_Companion.GetReference() akRef2 = Alias\_Object.GetReference() aiValue1 = \*STANDARD USAGE\* is to use this to specify which particular "SpecificAliases" quest you want aiValue2 = \*STANDARD USAGE\* is to use this to specify quest settings, for example "quest completes on object pickup" vs "quest completes on object returned to quest giver" see globals prefixed "COMP\_Enum\_Q
