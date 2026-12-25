---
type: "fonction IDA"
adresse: "0x142B6CEA0"
cheat_engine: "Project76Profile.exe+2B6CEA0"
categorie: "Armes"
reglages: 1
explique: "Non"
---
# sub\_142B6CEA0

- IDA : `0x142B6CEA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2B6CEA0`
- Catégorie supposée : Armes

## Réglages lus

- [[fArrowBounceLinearSpeed]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(float *)v67 = ((-v65[0] * *(float *)(v7 + 144)) + (-v66 * *(float *)(v7 + 112))) * fArrowBounceLinearSpeed;
*((float *)v67 + 1) = (v50 + v51) * fArrowBounceLinearSpeed;
```

Valeurs des réglages dans l’exe :

- [[fArrowBounceLinearSpeed]] = 0.1
