---
type: "formule"
role: "L'allonge de l'arme ne compte pas ici."
calcul: "fCombatBashReach × Taille personnage"
categorie: "Armes"
certitude: "lu dans le code"
---
# Portée d'un coup de crosse

Système : [[Combat et armes]] · Catégorie : [[Formules - Armes]]

L'allonge de l'arme ne compte pas ici.

```text
fCombatBashReach × Taille personnage
```

- Exemple : Taille personnage = 1
- Résultat : **141,0**
- Certitude : lu dans le code
- Fonction : [[sub_1429752F0]]
- Cheat Engine : `Project76Profile.exe+29752F0`
- Appelée par : `sub_14297B520`<br>[[sub_14297E180]]<br>[[sub_1429805D0]]<br>[[sub_142AD8250]]<br>… (7 en tout)

## Réglages utilisés

- [[fCombatBashReach]] = 141
