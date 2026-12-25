---
type: "fonction IDA"
adresse: "0x140AB7AC0"
cheat_engine: "Project76Profile.exe+AB7AC0"
categorie: "Réseau et serveur"
reglages: 1
explique: "Non"
---
# sub\_140AB7AC0

- IDA : `0x140AB7AC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+AB7AC0`
- Catégorie supposée : Réseau et serveur

## Réglages lus

- [[uShutdownCallbackTimeout|uShutdownCallbackTimeout:BIEvents]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v14 = v13 + 1000000LL * uShutdownCallbackTimeout;
```

Valeurs des réglages dans l’exe :

- [[uShutdownCallbackTimeout]] = 5000
