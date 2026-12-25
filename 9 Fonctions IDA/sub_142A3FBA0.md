---
type: "fonction IDA"
adresse: "0x142A3FBA0"
cheat_engine: "Project76Profile.exe+2A3FBA0"
categorie: "Autres"
reglages: 1
explique: "Non"
---
# sub\_142A3FBA0

- IDA : `0x142A3FBA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2A3FBA0`
- Catégorie supposée : Autres

## Réglages lus

- [[fFirstPersonLookAtVertOffset]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(float *)(a2 + 8) = fFirstPersonLookAtVertOffset + *(float *)(a2 + 8);
```

Valeurs des réglages dans l’exe :

- [[fFirstPersonLookAtVertOffset]] = 0
