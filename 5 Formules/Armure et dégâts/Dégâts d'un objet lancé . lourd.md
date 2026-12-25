---
type: "formule"
role: "Objet à partir de fPhysicsDamage3Mass."
calcul: "(fPhysicsDamageSpeedMult × Vitesse + fPhysicsDamageSpeedBase) × fPhysicsDamage3Damage"
categorie: "Armure et dégâts"
certitude: "lu dans le code"
aliases: ["Dégâts d'un objet lancé : lourd"]
---
# Dégâts d'un objet lancé : lourd

Système : [[Combat et armes]] · Catégorie : [[Formules - Armure et dégâts]]

Objet à partir de fPhysicsDamage3Mass.

```text
(fPhysicsDamageSpeedMult × Vitesse + fPhysicsDamageSpeedBase) × fPhysicsDamage3Damage
```

- Exemple : Vitesse = 1000
- Résultat : **110,0**
- Certitude : lu dans le code
- Fonction : [[sub_14154D670]]
- Cheat Engine : `Project76Profile.exe+154D670`
- Appelée par : `sub_14153F440`

## Réglages utilisés

- [[fPhysicsDamageSpeedMult]] = 0,0001
- [[fPhysicsDamageSpeedBase]] = 1
- [[fPhysicsDamage3Damage]] = 100
