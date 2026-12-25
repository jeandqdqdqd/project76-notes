---
type: "formule"
role: "Mets 1 pour oui et 0 pour non."
calcul: "(1 + Alerte × fSneakAlertMod + Dort × fSneakSleepMod + Combat × fSneakCombatMod) × Compétence perception"
categorie: "Discrétion"
certitude: "noms supposés"
---
# Perception selon l'état du PNJ

Système : [[Discrétion]] · Catégorie : [[Formules - Discrétion]]

Mets 1 pour oui et 0 pour non.

```text
(1 + Alerte × fSneakAlertMod + Dort × fSneakSleepMod + Combat × fSneakCombatMod) × Compétence perception
```

- Exemple : Alerte = 0, Dort = 0, Combat = 1, Compétence perception = 50
- Résultat : **30,0**
- Certitude : noms supposés
- Fonction : [[sub_141573910]]
- Cheat Engine : `Project76Profile.exe+1573910`
- Appelée par : [[sub_142905820]]<br>[[sub_142962AA0]]

## Réglages utilisés

- [[fSneakAlertMod]] = 0
- [[fSneakSleepMod]] = 0
- [[fSneakCombatMod]] = -0,4
