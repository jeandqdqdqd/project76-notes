---
type: "fonction IDA"
adresse: "0x1429CAEC0"
cheat_engine: "Project76Profile.exe+29CAEC0"
categorie: "Déplacement des PNJ"
reglages: 1
explique: "Non"
---
# sub\_1429CAEC0

- IDA : `0x1429CAEC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+29CAEC0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- [[fActivateDoorFailedTimer|fActivateDoorFailedTimer:Pathing]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(_DWORD *)(result + 1396) = fActivateDoorFailedTimer;
```

Valeurs des réglages dans l’exe :

- [[fActivateDoorFailedTimer]] = 5
