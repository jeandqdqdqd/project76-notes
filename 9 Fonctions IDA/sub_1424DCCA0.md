---
type: "fonction IDA"
adresse: "0x1424DCCA0"
cheat_engine: "Project76Profile.exe+24DCCA0"
categorie: "Autres"
reglages: 6
explique: "Non"
---
# sub\_1424DCCA0

- IDA : `0x1424DCCA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+24DCCA0`
- Catégorie supposée : Autres

## Réglages lus

- `fJetpackDrainInital`
- `fJetpackDrainSustained`
- [[fJetpackThrustInitial]]
- [[fJetpackThrustSustained]]
- [[fJetpackTimeToSustained]]
- `fPowerArmorPowerDrainPerActionPoint`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
else v10 = ((1.0 - ((fJetpackTimeToSustained - v11) / fJetpackTimeToSustained)) * fJetpackThrustSustained) + (fJetpackThrustInitial * ((fJetpackTimeToSustained - v11) / fJetpackTimeToSustained));
```

Valeurs des réglages dans l’exe :

- [[fJetpackTimeToSustained]] = 0.15
- [[fJetpackThrustSustained]] = 85
- [[fJetpackThrustInitial]] = 768
