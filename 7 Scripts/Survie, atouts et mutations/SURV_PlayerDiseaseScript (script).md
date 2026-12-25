---
type: "script"
role: "Gère les maladies du joueur"
categorie: "Survie, atouts et mutations"
code: "Oui"
---
# SURV\_PlayerDiseaseScript (script)

Système : [[Joueur]] · Catégorie : [[Scripts - Survie, atouts et mutations]]

Gère les maladies du joueur

- Contient du code : **Oui**
- Certitude : note du développeur
- Nom interne : `Player` (numéro `00000007`)
- Fichier : `papyrus/surv_playerdiseasescript.psc`

> Chance to gain disease from various activities FUNCTIONS: Function RollForDisease(int Chance, Spell DiseaseToCast, ObjectReference Caster) - ALWAYS call this when trying to give player diseases via script, it takes Endurance and SURV\_DiseaseChanceMult actorvalues into consideration Function ForceDiseaseChance(Form DiseaseRiskForm, int ForceChance = 100) - goes through all the normal motions of disease risk (messaging, etc.) but with a forced chance to gain the disease (assuming no-protection) Function CureAllDiseases() - Cure all the diseases on this player Function CureRandomDisease() - Cures
