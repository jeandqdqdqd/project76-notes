---
type: "formule"
role: "Objet entre fPhysicsDamage1Mass et fPhysicsDamage2Mass. Rien sous fPhysicsDamageSpeedMin."
calcul: "(fPhysicsDamageSpeedMult × Vitesse + fPhysicsDamageSpeedBase) × fPhysicsDamage1Damage"
categorie: "Armure et dégâts"
certitude: "lu dans le code"
aliases: ["Dégâts d'un objet lancé : petit"]
---
# Dégâts d'un objet lancé : petit

Système : [[Combat et armes]] · Catégorie : [[Formules - Armure et dégâts]]

Objet entre fPhysicsDamage1Mass et fPhysicsDamage2Mass. Rien sous fPhysicsDamageSpeedMin.

```text
(fPhysicsDamageSpeedMult × Vitesse + fPhysicsDamageSpeedBase) × fPhysicsDamage1Damage
```

- Exemple : Vitesse = 1000
- Résultat : **1,1**
- Certitude : lu dans le code
- Fonction : [[sub_14154D670]]
- Cheat Engine : `Project76Profile.exe+154D670`
- Appelée par : `sub_14153F440`

## Réglages utilisés

- [[fPhysicsDamageSpeedMult]] = 0,0001
- [[fPhysicsDamageSpeedBase]] = 1
- [[fPhysicsDamage1Damage]] = 1
