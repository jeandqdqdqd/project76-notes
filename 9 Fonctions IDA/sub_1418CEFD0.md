---
type: "fonction IDA"
adresse: "0x1418CEFD0"
cheat_engine: "Project76Profile.exe+18CEFD0"
categorie: "Armes"
reglages: 8
explique: "Non"
---
# sub\_1418CEFD0

- IDA : `0x1418CEFD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+18CEFD0`
- Catégorie supposée : Armes

## Réglages lus

- `fAimModelRecoilArcDegMultipleCrippledLimbMult`
- `fAimModelRecoilArcDegSingleCrippledLimbMult`
- `fAimModelRecoilMaxDegMultipleCrippledLimbMult`
- `fAimModelRecoilMaxDegSingleCrippledLimbMult`
- `fAimModelRecoilMaxYawDeg`
- `fAimModelRecoilMinDegMultipleCrippledLimbMult`
- `fAimModelRecoilMinDegSingleCrippledLimbMult`
- [[fAimModelRecoilRunawayExp]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v16 = powf(v15, fAimModelRecoilRunawayExp);
```

Valeurs des réglages dans l’exe :

- [[fAimModelRecoilRunawayExp]] = 3
