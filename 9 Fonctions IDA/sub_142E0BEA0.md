---
type: "fonction IDA"
adresse: "0x142E0BEA0"
cheat_engine: "Project76Profile.exe+2E0BEA0"
categorie: "Combat"
reglages: 1
explique: "Non"
---
# sub\_142E0BEA0

- IDA : `0x142E0BEA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2E0BEA0`
- Catégorie supposée : Combat

## Réglages lus

- [[iCombatPathingSplineSubSegmentCount]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
for ( i = 1.0 / iCombatPathingSplineSubSegmentCount; v27 <= iCombatPathingSplineSubSegmentCount; v20 = *((float *)&v50 + 2) ) {
```

Valeurs des réglages dans l’exe :

- [[iCombatPathingSplineSubSegmentCount]] = 10
