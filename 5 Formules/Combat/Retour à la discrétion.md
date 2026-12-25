---
type: "formule"
role: "Points regagnés par seconde, jusqu'à fCombatStealthPointMax. Calcul simplifié : le code ajoute des délais."
calcul: "MAX((1 - Niveau alerte) × fCombatStealthPointRegenAlertMult ; fCombatStealthPointRegenMin)"
categorie: "Combat"
certitude: "noms supposés"
---
# Retour à la discrétion

Système : [[Combat et armes]] · Catégorie : [[Formules - Combat]]

Points regagnés par seconde, jusqu'à fCombatStealthPointMax. Calcul simplifié : le code ajoute des délais.

```text
MAX((1 - Niveau alerte) × fCombatStealthPointRegenAlertMult ; fCombatStealthPointRegenMin)
```

- Exemple : Niveau alerte = 0,5
- Résultat : **25,0**
- Certitude : noms supposés
- Fonction : [[sub_142C1DE30]]
- Cheat Engine : `Project76Profile.exe+2C1DE30`
- Appelée par : [[sub_142C02930]]<br>`sub_142C0F6C0`

## Réglages utilisés

- [[fCombatStealthPointRegenAlertMult]] = 50
- [[fCombatStealthPointRegenMin]] = 2
