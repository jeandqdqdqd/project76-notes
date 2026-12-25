---
type: "fonction IDA"
adresse: "0x142ECB1A0"
cheat_engine: "Project76Profile.exe+2ECB1A0"
categorie: "Autres"
reglages: 1
explique: "Non"
---
# sub\_142ECB1A0

- IDA : `0x142ECB1A0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2ECB1A0`
- Catégorie supposée : Autres

## Réglages lus

- [[fLockMaxAngle]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
s00146E1( v5, ((*(float *)(v5 + 76) - *(float *)(v5 + 72)) * (a2 / fLockMaxAngle)) + *(float *)(v5 + 72), 0);
```

Valeurs des réglages dans l’exe :

- [[fLockMaxAngle]] = 90
