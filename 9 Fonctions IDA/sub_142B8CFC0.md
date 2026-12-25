---
type: "fonction IDA"
adresse: "0x142B8CFC0"
cheat_engine: "Project76Profile.exe+2B8CFC0"
categorie: "VATS"
reglages: 1
explique: "Non"
---
# sub\_142B8CFC0

- IDA : `0x142B8CFC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2B8CFC0`
- Catégorie supposée : VATS

## Réglages lus

- [[fVATSAimAtDistance]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( fsqrt(((v30[0] * v30[0]) + (v16 * v16)) + (v31 * v31)) > fVATSAimAtDistance ) {
```

Valeurs des réglages dans l’exe :

- [[fVATSAimAtDistance]] = 0
