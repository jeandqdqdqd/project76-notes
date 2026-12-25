---
type: "fonction IDA"
adresse: "0x140CA3FB0"
cheat_engine: "Project76Profile.exe+CA3FB0"
categorie: "Technique et tests"
reglages: 3
explique: "Non"
---
# sub\_140CA3FB0

- IDA : `0x140CA3FB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+CA3FB0`
- Catégorie supposée : Technique et tests
- Nom dans la carte du démarrage : `TES_LeaveInterior`

## Réglages lus

- `bPreemptivelyUnloadCells:General`
- [[iLargeIntRefCount|iLargeIntRefCount:General]]
- [[uGridsToLoad|uGridsToLoad:General]]

## Démarrage

- Chargement du monde : Placement du joueur
- Voir [[Démarrage du jeu]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( bPreemptivelyUnloadCells != 0 && v18 != 0 && ((*(_QWORD *)(v18 + 168) - *(_QWORD *)(v18 + 160)) >> 3) > iLargeIntRefCount ) {
```

Valeurs des réglages dans l’exe :

- [[iLargeIntRefCount]] = 1000
