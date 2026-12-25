---
type: "fonction IDA"
adresse: "0x140CA7AD0"
cheat_engine: "Project76Profile.exe+CA7AD0"
categorie: "Autres"
reglages: 1
explique: "Non"
---
# sub\_140CA7AD0

- IDA : `0x140CA7AD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+CA7AD0`
- Catégorie supposée : Autres

## Réglages lus

- [[fGetMaterialPickHeightOffset]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v14[2] = v6 - fGetMaterialPickHeightOffset;
v15[2] = v6 + fGetMaterialPickHeightOffset;
```

Valeurs des réglages dans l’exe :

- [[fGetMaterialPickHeightOffset]] = 64
