---
type: "fonction IDA"
adresse: "0x142ADE3C0"
cheat_engine: "Project76Profile.exe+2ADE3C0"
categorie: "Commandes"
reglages: 1
explique: "Non"
---
# sub\_142ADE3C0

- IDA : `0x142ADE3C0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2ADE3C0`
- Catégorie supposée : Commandes

## Réglages lus

- [[fDualCastChordTime|fDualCastChordTime:Controls]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( v8 != 0.0 && fDualCastChordTime <= *(float *)(a2 + 60) && (result = (*(__int64 (__fastcall **)(__int64))(*(_QWORD *)a2 + 16LL))(a2), v6 = qword_148935D10, *(_QWORD *)result == qword_148935D10) || *(float *)(a2 + 56) == 0.0 && *(float *)(a2 + 60) >= 0.0 ) {
```

Valeurs des réglages dans l’exe :

- [[fDualCastChordTime]] = 0.05
