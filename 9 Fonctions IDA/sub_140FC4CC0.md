---
type: "fonction IDA"
adresse: "0x140FC4CC0"
cheat_engine: "Project76Profile.exe+FC4CC0"
categorie: "Graphismes"
reglages: 1
explique: "Non"
---
# sub\_140FC4CC0

- IDA : `0x140FC4CC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+FC4CC0`
- Catégorie supposée : Graphismes

## Réglages lus

- [[fWaveOffsetRange|fWaveOffsetRange:Grass]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(_DWORD *)(320LL * **a1 + *(_QWORD *)a1[2] + 28) = fWaveOffsetRange;
```

Valeurs des réglages dans l’exe :

- [[fWaveOffsetRange]] = 1.75
