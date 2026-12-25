---
type: "fonction IDA"
adresse: "0x140ECF1B0"
cheat_engine: "Project76Profile.exe+ECF1B0"
categorie: "Atelier et CAMP"
reglages: 1
explique: "Oui"
---
# sub\_140ECF1B0

- IDA : `0x140ECF1B0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+ECF1B0`
- Catégorie supposée : Atelier et CAMP

## Réglages lus

- [[fWorkshopWireMaxLength]]

## Formules

- [[Longueur maximum d'un câble]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
return (fWorkshopWireMaxLength * fWorkshopWireMaxLength) >= ((((v5 - v8) * (v5 - v8)) + ((v4 - v7) * (v4 - v7))) + ((v6 - v9) * (v6 - v9)));
```

Valeurs des réglages dans l’exe :

- [[fWorkshopWireMaxLength]] = 1100
