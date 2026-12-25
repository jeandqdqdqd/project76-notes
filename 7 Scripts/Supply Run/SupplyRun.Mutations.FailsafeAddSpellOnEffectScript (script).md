---
type: "script"
role: "Ajoute un autre sort si le premier échoue"
categorie: "Supply Run"
code: "Oui"
aliases: ["SupplyRun:Mutations:FailsafeAddSpellOnEffectScript (script)"]
---
# SupplyRun:Mutations:FailsafeAddSpellOnEffectScript (script)

Système : [[Quêtes et dialogues]] · Catégorie : [[Scripts - Supply Run]]

Ajoute un autre sort si le premier échoue

- Contient du code : **Oui**
- Certitude : note du développeur
- Quête ou objet lié : Invisibility Manager
- Nom interne : `zzzDailyOps_MutationManager_ActiveCamouflage_Invisibility` (numéro `005D22BD`)
- Fichier : `papyrus/supplyrun/mutations/failsafeaddspelloneffectscript.psc`

> Add another spell on target if initial fails. Good for recasting failed spells.

## Fonctions du moteur appelées

[[actor.AddSpell|AddSpell]], [[actor.HasSpell|HasSpell]], [[actor.RemoveSpell|RemoveSpell]]
