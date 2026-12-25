---
type: "formule"
role: "Distance maximum d'un coup, en unités du jeu. fCombatDistance est lu par sub_1415780B0, que cette fonction appelle."
calcul: "Allonge × fCombatDistance × Taille personnage"
categorie: "Armes"
certitude: "lu dans le code"
---
# Portée de mêlée

Système : [[Combat et armes]] · Catégorie : [[Formules - Armes]]

Distance maximum d'un coup, en unités du jeu. fCombatDistance est lu par sub\_1415780B0, que cette fonction appelle.

```text
Allonge × fCombatDistance × Taille personnage
```

- Exemple : Allonge = 1, Taille personnage = 1
- Résultat : **141,0**
- Certitude : lu dans le code
- Fonction : [[sub_1429752F0]]
- Cheat Engine : `Project76Profile.exe+29752F0`
- Appelée par : `sub_14297B520`<br>[[sub_14297E180]]<br>[[sub_1429805D0]]<br>[[sub_142AD8250]]<br>… (7 en tout)

## Réglages utilisés

- [[fCombatDistance]] = 141
