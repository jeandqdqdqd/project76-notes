---
type: "fonction IDA"
adresse: "0x1447EBFC0"
cheat_engine: "Project76Profile.exe+47EBFC0"
categorie: "Animation et physique"
reglages: 1
explique: "Non"
---
# sub\_1447EBFC0

- IDA : `0x1447EBFC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+47EBFC0`
- Catégorie supposée : Animation et physique

## Réglages lus

- [[fHavokWindMultiplier|fHavokWindMultiplier:HAVOK]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(float *)(*(_QWORD *)(xmmword_148BAEED8 + 8 * i) + 32LL) = fHavokWindMultiplier * a2[2];
*(float *)(*(_QWORD *)(xmmword_148BAEED8 + 8 * i) + 36LL) = fHavokWindMultiplier * a2[3];
```

Valeurs des réglages dans l’exe :

- [[fHavokWindMultiplier]] = 1500
