---
type: "fonction IDA"
adresse: "0x1429CDDC0"
cheat_engine: "Project76Profile.exe+29CDDC0"
categorie: "PNJ et IA"
reglages: 1
explique: "Non"
---
# sub\_1429CDDC0

- IDA : `0x1429CDDC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+29CDDC0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fAIHoldDefaultHeadTrackTimer]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( v9 != 0 ) *(_DWORD *)(v9 + 740) = fAIHoldDefaultHeadTrackTimer;
```

Valeurs des réglages dans l’exe :

- [[fAIHoldDefaultHeadTrackTimer]] = 5
