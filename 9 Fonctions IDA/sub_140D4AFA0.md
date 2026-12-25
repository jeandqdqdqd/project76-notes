---
type: "fonction IDA"
adresse: "0x140D4AFA0"
cheat_engine: "Project76Profile.exe+D4AFA0"
categorie: "Graphismes"
reglages: 1
explique: "Non"
---
# sub\_140D4AFA0

- IDA : `0x140D4AFA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+D4AFA0`
- Catégorie supposée : Graphismes

## Réglages lus

- [[uMaxSkinDecalPerActor|uMaxSkinDecalPerActor:Decals]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( *(unsigned __int16 *)(v9 + 324) >= uMaxSkinDecalPerActor ) {
```

Valeurs des réglages dans l’exe :

- [[uMaxSkinDecalPerActor]] = 25
