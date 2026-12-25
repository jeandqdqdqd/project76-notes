---
type: "fonction IDA"
adresse: "0x140CEED50"
cheat_engine: "Project76Profile.exe+CEED50"
categorie: "Technique et tests"
reglages: 1
explique: "Non"
---
# sub\_140CEED50

- IDA : `0x140CEED50` (touche **G**)
- Cheat Engine : `Project76Profile.exe+CEED50`
- Catégorie supposée : Technique et tests

## Réglages lus

- [[fMasterFilePreLoadMB|fMasterFilePreLoadMB:General]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
case 0xFFFFFFFD: v4 = (fMasterFilePreLoadMB * 1024.0) * 1024.0;
```

Valeurs des réglages dans l’exe :

- [[fMasterFilePreLoadMB]] = 40
