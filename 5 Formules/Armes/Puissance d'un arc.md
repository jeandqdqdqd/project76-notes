---
type: "formule"
role: "Puissance de 0 à 1 selon le temps où l'arc est tendu. Avant fArrowBowMinTime, c'est fArrowMinPower."
calcul: "MIN(MAX((Temps tendu - fArrowBowMinTime) ÷ ((fBowDrawTime - fArrowBowMinTime) ÷ Vitesse arme) × (1 - fArrowMinPower) + fArrowMinPower ; 0) ; 1)"
categorie: "Armes"
certitude: "lu dans le code"
---
# Puissance d'un arc

Système : [[Combat et armes]] · Catégorie : [[Formules - Armes]]

Puissance de 0 à 1 selon le temps où l'arc est tendu. Avant fArrowBowMinTime, c'est fArrowMinPower.

```text
MIN(MAX((Temps tendu - fArrowBowMinTime) ÷ ((fBowDrawTime - fArrowBowMinTime) ÷ Vitesse arme) × (1 - fArrowMinPower) + fArrowMinPower ; 0) ; 1)
```

- Exemple : Temps tendu = 1,2, Vitesse arme = 1
- Résultat : **0,65**
- Certitude : lu dans le code
- Fonction : [[sub_141579EE0]]
- Cheat Engine : `Project76Profile.exe+1579EE0`
- Appelée par : `sub_141144010`<br>`sub_1416423C0`<br>`sub_1418CFDD0`<br>`sub_14295CED0`<br>… (5 en tout)

## Réglages utilisés

- [[fArrowBowMinTime]] = 0,8
- [[fBowDrawTime]] = 1,6667
- [[fArrowMinPower]] = 0,35
