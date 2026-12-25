---
type: "fonction IDA"
adresse: "0x142CDEFF0"
cheat_engine: "Project76Profile.exe+2CDEFF0"
categorie: "PNJ et IA"
reglages: 1
explique: "Non"
---
# sub\_142CDEFF0

- IDA : `0x142CDEFF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CDEFF0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatRangedDistance]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
return fCombatRangedDistance < *(float *)(*(_QWORD *)(*(_QWORD *)(*(_QWORD *)(*(_QWORD *)(*((_QWORD *)NtCurrentTeb()->ThreadLocalStoragePointer + TlsIndex) + 1328LL) + 360LL) + 112LL) + 88LL) + 456LL) && s00B2F21() != 0;
```

Valeurs des réglages dans l’exe :

- [[fCombatRangedDistance]] = 1024
