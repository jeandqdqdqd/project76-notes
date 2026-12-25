---
type: "fonction IDA"
adresse: "0x142CB3CE0"
cheat_engine: "Project76Profile.exe+2CB3CE0"
categorie: "Combat"
reglages: 3
explique: "Non"
---
# sub\_142CB3CE0

- IDA : `0x142CB3CE0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CB3CE0`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatAcquireObjectDisarmedTime]]
- `fCombatAcquireObjectMinimumTargetDistance`
- `fCombatAcquireObjectRetryDelay`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (dword_14892C73C - *(float *)s00AFBFF(*(_QWORD *)(v7 + 96), &v22, &qword_14893EA60)) >= fCombatAcquireObjectDisarmedTime ) {
```

Valeurs des réglages dans l’exe :

- [[fCombatAcquireObjectDisarmedTime]] = 30
