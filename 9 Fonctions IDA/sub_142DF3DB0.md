---
type: "fonction IDA"
adresse: "0x142DF3DB0"
cheat_engine: "Project76Profile.exe+2DF3DB0"
categorie: "PNJ et IA"
reglages: 1
explique: "Non"
---
# sub\_142DF3DB0

- IDA : `0x142DF3DB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2DF3DB0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatPathingIncompletePathMinDistance]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( s0071111( a1, *(_QWORD *)(result + 432) + 8 * ((*(_DWORD *)(result + 448) - 1) + 4LL * (*(_DWORD *)(result + 448) - 1) + 2)) != 0 || (*(_BYTE *)((result = *(_QWORD *)(a1 + 8)) + 210) & 1) != 0 && (v8 = *(_QWORD *)(a1 + 88), v9 = *(float **)(v8 + 432), result = (*(_DWORD *)(v8 + 448) - 1), v10 = v9[6] - v9[10 * result + 6], v11 = v9[5] - v9[10 * result + 5], ((((v12 = v9[4] - v9[10 * result + 4]) * v12) + (v11 * v11)) + (v10 * v10)) > (fCombatPathingIncompletePathMinDistance * fCombatPathingIncompletePathMinDistance)) ) {
```

Valeurs des réglages dans l’exe :

- [[fCombatPathingIncompletePathMinDistance]] = 64
