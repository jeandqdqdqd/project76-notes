---
type: "fonction IDA"
adresse: "0x1429CDFB0"
cheat_engine: "Project76Profile.exe+29CDFB0"
categorie: "PNJ et IA"
reglages: 1
explique: "Non"
---
# sub\_1429CDFB0

- IDA : `0x1429CDFB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+29CDFB0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fAIHoldDefaultHeadTrackTimer]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( *v8 != 0 && v7 != 0 ) *(_DWORD *)(v7 + 740) = fAIHoldDefaultHeadTrackTimer;
```

Valeurs des réglages dans l’exe :

- [[fAIHoldDefaultHeadTrackTimer]] = 5
