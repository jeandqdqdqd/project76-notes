---
type: "fonction IDA"
adresse: "0x141AF6FB0"
cheat_engine: "Project76Profile.exe+1AF6FB0"
categorie: "Autres"
reglages: 1
explique: "Non"
---
# sub\_141AF6FB0

- IDA : `0x141AF6FB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+1AF6FB0`
- Catégorie supposée : Autres

## Réglages lus

- [[fEyeMaxTimeOnTargetBeforeSaccade]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v1 = (fEyeMaxTimeOnTargetBeforeSaccade - *(float *)dword_1487BB4E0) * 0.032258064;
```

Valeurs des réglages dans l’exe :

- [[fEyeMaxTimeOnTargetBeforeSaccade]] = 2
