---
type: "fonction IDA"
adresse: "0x142EDEA80"
cheat_engine: "Project76Profile.exe+2EDEA80"
categorie: "Interface et Pip-Boy"
reglages: 3
explique: "Non"
---
# sub\_142EDEA80

- IDA : `0x142EDEA80` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2EDEA80`
- Catégorie supposée : Interface et Pip-Boy

## Réglages lus

- [[fDefaultFOV|fDefaultFOV:Display]]
- [[fUICameraFarDistance|fUICameraFarDistance:Interface]]
- [[fUICameraNearDistance|fUICameraNearDistance:Interface]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(float *)(v10 + 400) = fUICameraFarDistance / fUICameraNearDistance;
```

Valeurs des réglages dans l’exe :

- [[fUICameraFarDistance]] = 15000
- [[fUICameraNearDistance]] = 15
