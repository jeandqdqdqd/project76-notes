---
type: "formule"
role: "Dans certains modes, deux réglages sont remplacés par des valeurs du jeu."
calcul: "((MAX(Dégâts - fPVPBaseWeapDmgMult × Dégâts base ; 0) × fPVPWeaponExtraMult + fPVPBaseWeapDmgMult × Dégâts base) × fPVPDamageFactor + fPVPDamageBase) × (((Vie cible - fPVPHealthBase) × fPVPHealthExtraMult + fPVPHealthBase) ÷ fPVPHealthBase)"
categorie: "Armure et dégâts"
certitude: "lu dans le code"
---
# Dégâts joueur contre joueur

Système : [[Combat et armes]] · Catégorie : [[Formules - Armure et dégâts]]

Dans certains modes, deux réglages sont remplacés par des valeurs du jeu.

```text
((MAX(Dégâts - fPVPBaseWeapDmgMult × Dégâts base ; 0) × fPVPWeaponExtraMult + fPVPBaseWeapDmgMult × Dégâts base) × fPVPDamageFactor + fPVPDamageBase) × (((Vie cible - fPVPHealthBase) × fPVPHealthExtraMult + fPVPHealthBase) ÷ fPVPHealthBase)
```

- Exemple : Dégâts = 50, Dégâts base = 40, Vie cible = 250
- Résultat : **75,0**
- Certitude : lu dans le code
- Fonction : [[sub_14157AD00]]
- Cheat Engine : `Project76Profile.exe+157AD00`
- Appelée par : [[sub_142B641E0]]

## Réglages utilisés

- [[fPVPBaseWeapDmgMult]] = 0
- [[fPVPWeaponExtraMult]] = 1
- [[fPVPDamageFactor]] = 1,5
- [[fPVPDamageBase]] = 0
- [[fPVPHealthBase]] = 250
- [[fPVPHealthExtraMult]] = 0,5
