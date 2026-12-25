---
type: "fonction IDA"
adresse: "0x144E4EEA0"
cheat_engine: "Project76Profile.exe+4E4EEA0"
categorie: "Graphismes"
reglages: 1
explique: "Non"
---
# sub\_144E4EEA0

- IDA : `0x144E4EEA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4E4EEA0`
- Catégorie supposée : Graphismes

## Réglages lus

- [[iStaticShadowUpdatesPerFrame|iStaticShadowUpdatesPerFrame:Display]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(_DWORD *)(a1 + 812) = iStaticShadowUpdatesPerFrame + v8;
```

Valeurs des réglages dans l’exe :

- [[iStaticShadowUpdatesPerFrame]] = 2
