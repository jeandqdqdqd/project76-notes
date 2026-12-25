---
type: "fonction IDA"
adresse: "0x142AE4ED0"
cheat_engine: "Project76Profile.exe+2AE4ED0"
categorie: "Déplacement des PNJ"
reglages: 1
explique: "Non"
---
# sub\_142AE4ED0

- IDA : `0x142AE4ED0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2AE4ED0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- [[fNodeDistanceThreshold|fNodeDistanceThreshold:Pathfinding]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( *(_DWORD *)(v21 + 16) == a4 && ((((v16 - *(float *)v21) * (v16 - *(float *)v21)) + ((v17 - *(float *)(v21 + 4)) * (v17 - *(float *)(v21 + 4)))) + ((v18 - *(float *)(v21 + 8)) * (v18 - *(float *)(v21 + 8)))) < (fNodeDistanceThreshold * fNodeDistanceThreshold) ) {
```

Valeurs des réglages dans l’exe :

- [[fNodeDistanceThreshold]] = 25
