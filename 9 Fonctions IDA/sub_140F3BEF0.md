---
type: "fonction IDA"
adresse: "0x140F3BEF0"
cheat_engine: "Project76Profile.exe+F3BEF0"
categorie: "Joueur"
reglages: 1
explique: "Non"
---
# sub\_140F3BEF0

- IDA : `0x140F3BEF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+F3BEF0`
- Catégorie supposée : Joueur

## Réglages lus

- [[fThirdPersonTransitionExtraAngularSpeed]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v7 = (fThirdPersonTransitionExtraAngularSpeed * 0.017453292) * *(float *)(a2 + 48);
```

Valeurs des réglages dans l’exe :

- [[fThirdPersonTransitionExtraAngularSpeed]] = 90
