---
type: "fonction IDA"
adresse: "0x144E1CAF0"
cheat_engine: "Project76Profile.exe+4E1CAF0"
categorie: "Graphismes"
reglages: 1
explique: "Non"
---
# sub\_144E1CAF0

- IDA : `0x144E1CAF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4E1CAF0`
- Catégorie supposée : Graphismes

## Réglages lus

- [[iTiledLightingMinLights|iTiledLightingMinLights:Display]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v10 = ((*(_QWORD *)(a1 + 384) - *(_QWORD *)(a1 + 376)) >> 3) + ((*(_QWORD *)(a1 + 408) - *(_QWORD *)(a1 + 400)) >> 3) >= iTiledLightingMinLights && *(_BYTE *)(a1 + 556) == 0;
```

Valeurs des réglages dans l’exe :

- [[iTiledLightingMinLights]] = 10
