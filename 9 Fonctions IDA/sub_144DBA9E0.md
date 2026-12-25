---
type: "fonction IDA"
adresse: "0x144DBA9E0"
cheat_engine: "Project76Profile.exe+4DBA9E0"
categorie: "Graphismes"
reglages: 1
explique: "Non"
---
# sub\_144DBA9E0

- IDA : `0x144DBA9E0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4DBA9E0`
- Catégorie supposée : Graphismes

## Réglages lus

- [[fDefaultFOV|fDefaultFOV:Display]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(float *)(a1 + 420) = a2 / fDefaultFOV;
```

Valeurs des réglages dans l’exe :

- [[fDefaultFOV]] = 80
