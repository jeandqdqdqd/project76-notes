---
type: "fonction IDA"
adresse: "0x142AFFCC0"
cheat_engine: "Project76Profile.exe+2AFFCC0"
categorie: "PNJ et IA"
reglages: 1
explique: "Non"
---
# sub\_142AFFCC0

- IDA : `0x142AFFCC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2AFFCC0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fFleeDistanceInterior]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v18 = v15 + (v28 * fFleeDistanceInterior);
v19 = v14 + (v27 * fFleeDistanceInterior);
v26 = (v26 * fFleeDistanceInterior) + *(float *)(a3 + 112);
```

Valeurs des réglages dans l’exe :

- [[fFleeDistanceInterior]] = 3000
