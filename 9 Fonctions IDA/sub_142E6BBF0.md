---
type: "fonction IDA"
adresse: "0x142E6BBF0"
cheat_engine: "Project76Profile.exe+2E6BBF0"
categorie: "Caméra"
reglages: 1
explique: "Non"
---
# sub\_142E6BBF0

- IDA : `0x142E6BBF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2E6BBF0`
- Catégorie supposée : Caméra

## Réglages lus

- [[fTweenCamRotAngle|fTweenCamRotAngle:Camera]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(float *)(a1 + 72) = -fTweenCamRotAngle;
*(_DWORD *)(a1 + 72) = fTweenCamRotAngle;
case 4: *(_DWORD *)(a1 + 68) = fTweenCamRotAngle;
```

Valeurs des réglages dans l’exe :

- [[fTweenCamRotAngle]] = 0.05
