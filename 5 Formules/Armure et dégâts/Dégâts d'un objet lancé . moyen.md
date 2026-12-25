---
type: "formule"
role: "Objet entre fPhysicsDamage2Mass et fPhysicsDamage3Mass."
calcul: "(fPhysicsDamageSpeedMult × Vitesse + fPhysicsDamageSpeedBase) × fPhysicsDamage2Damage"
categorie: "Armure et dégâts"
certitude: "lu dans le code"
aliases: ["Dégâts d'un objet lancé : moyen"]
---
# Dégâts d'un objet lancé : moyen

Système : [[Combat et armes]] · Catégorie : [[Formules - Armure et dégâts]]

Objet entre fPhysicsDamage2Mass et fPhysicsDamage3Mass.

```text
(fPhysicsDamageSpeedMult × Vitesse + fPhysicsDamageSpeedBase) × fPhysicsDamage2Damage
```

- Exemple : Vitesse = 1000
- Résultat : **5,5**
- Certitude : lu dans le code
- Fonction : [[sub_14154D670]]
- Cheat Engine : `Project76Profile.exe+154D670`
- Appelée par : `sub_14153F440`

## Réglages utilisés

- [[fPhysicsDamageSpeedMult]] = 0,0001
- [[fPhysicsDamageSpeedBase]] = 1
- [[fPhysicsDamage2Damage]] = 5
