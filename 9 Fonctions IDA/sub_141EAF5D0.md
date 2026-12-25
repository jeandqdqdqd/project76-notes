---
type: "fonction IDA"
adresse: "0x141EAF5D0"
cheat_engine: "Project76Profile.exe+1EAF5D0"
categorie: "Autres"
reglages: 1
explique: "Non"
---
# sub\_141EAF5D0

- IDA : `0x141EAF5D0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+1EAF5D0`
- Catégorie supposée : Autres

## Réglages lus

- [[fMotdRefreshTime]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(_QWORD *)(a1 + 776) = ticks + 10000000LL * fMotdRefreshTime;
```

Valeurs des réglages dans l’exe :

- [[fMotdRefreshTime]] = 600
