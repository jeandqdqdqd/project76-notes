---
type: "formule"
role: "Amplitude du tremblement. Le jeu la multiplie par sinus(Temps ÷ fArrowWobblePeriod × 2π)."
calcul: "(1 - Temps ÷ (fArrowWobbleDuration × Force tir)) ÷ (fArrowWobbleCurve + Temps ÷ (fArrowWobbleDuration × Force tir)) × fArrowWobbleAmplitude × Force tir × fArrowWobbleCurve"
categorie: "Armes"
certitude: "lu dans le code"
---
# Tremblement d'une flèche

Système : [[Combat et armes]] · Catégorie : [[Formules - Armes]]

Amplitude du tremblement. Le jeu la multiplie par sinus(Temps ÷ fArrowWobblePeriod × 2π).

```text
(1 - Temps ÷ (fArrowWobbleDuration × Force tir)) ÷ (fArrowWobbleCurve + Temps ÷ (fArrowWobbleDuration × Force tir)) × fArrowWobbleAmplitude × Force tir × fArrowWobbleCurve
```

- Exemple : Temps = 0,2, Force tir = 1
- Résultat : **0,0667**
- Certitude : lu dans le code
- Fonction : [[sub_142B71F90]]
- Cheat Engine : `Project76Profile.exe+2B71F90`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fArrowWobbleDuration]] = 1
- [[fArrowWobbleCurve]] = 1
- [[fArrowWobbleAmplitude]] = 0,1
