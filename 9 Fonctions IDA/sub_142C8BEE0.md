---
type: "fonction IDA"
adresse: "0x142C8BEE0"
cheat_engine: "Project76Profile.exe+2C8BEE0"
categorie: "Armes"
reglages: 1
explique: "Oui"
---
# sub\_142C8BEE0

- IDA : `0x142C8BEE0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2C8BEE0`
- Catégorie supposée : Armes

## Réglages lus

- [[fCombatThreatViewCone]]

## Formules

- [[Demi-angle de vue d'une menace]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
return ((fCombatThreatViewCone * 0.017453292) * 0.5) > fabs(v7 * v8);
return ((fCombatThreatViewCone * 0.017453292) * 0.5) > fabs(v7 * v8);
```

Valeurs des réglages dans l’exe :

- [[fCombatThreatViewCone]] = 120
