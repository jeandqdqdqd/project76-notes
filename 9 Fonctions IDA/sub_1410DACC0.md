---
type: "fonction IDA"
adresse: "0x1410DACC0"
cheat_engine: "Project76Profile.exe+10DACC0"
categorie: "Joueur"
reglages: 1
explique: "Non"
---
# sub\_1410DACC0

- IDA : `0x1410DACC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+10DACC0`
- Catégorie supposée : Joueur

## Réglages lus

- [[fHackLevelMult]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v6 += ((unsigned __int16)s005ED8B(v2, 0) * fHackLevelMult);
```

Valeurs des réglages dans l’exe :

- [[fHackLevelMult]] = 0.25
