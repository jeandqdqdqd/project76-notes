---
type: "formule"
role: "Plus le câble est long, plus il pend."
calcul: "(fWorkshopSplineMaxSlack - fWorkshopSplineMinSlack) × (1 - (fWorkshopWireMaxLength ^ 2 - MIN(fWorkshopWireMaxLength ^ 2 ; Longueur ^ 2)) ÷ fWorkshopWireMaxLength ^ 2) + fWorkshopSplineMinSlack"
categorie: "Atelier et CAMP"
certitude: "lu dans le code"
---
# Mou d'un câble

Système : [[CAMP et atelier]] · Catégorie : [[Formules - Atelier et CAMP]]

Plus le câble est long, plus il pend.

```text
(fWorkshopSplineMaxSlack - fWorkshopSplineMinSlack) × (1 - (fWorkshopWireMaxLength ^ 2 - MIN(fWorkshopWireMaxLength ^ 2 ; Longueur ^ 2)) ÷ fWorkshopWireMaxLength ^ 2) + fWorkshopSplineMinSlack
```

- Exemple : Longueur = 550
- Résultat : **0,075**
- Certitude : lu dans le code
- Fonction : [[sub_140E24BD0]]
- Cheat Engine : `Project76Profile.exe+E24BD0`
- Appelée par : `sub_140E74490`<br>[[sub_140EC7EC0]]

## Réglages utilisés

- [[fWorkshopSplineMaxSlack]] = 0,15
- [[fWorkshopSplineMinSlack]] = 0,05
- [[fWorkshopWireMaxLength]] = 1100
