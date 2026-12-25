---
type: "fonction IDA"
adresse: "0x142ECEDC0"
cheat_engine: "Project76Profile.exe+2ECEDC0"
categorie: "Interface et Pip-Boy"
reglages: 9
explique: "Non"
---
# sub\_142ECEDC0

- IDA : `0x142ECEDC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2ECEDC0`
- Catégorie supposée : Interface et Pip-Boy

## Réglages lus

- `bEnableMainMenuBink:General`
- `bPlayMainMenuMusic:General`
- `fAfkTimeoutSec:General`
- [[fMotdDisplayDelay]]
- `sCharGenQuest:General`
- `sMainMenuMusic:General`
- `sVideoMainMenu`
- [[uMainMenuDelayBeforeAllowSkip|uMainMenuDelayBeforeAllowSkip:General]]
- `uMenuMusicFormID:General`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( *(_BYTE *)(s006AFF5(v15) + 252) == 0 && *(_BYTE *)(a1 + 401) == 0 && a3 - *(_QWORD *)(a1 + 384) >= uMainMenuDelayBeforeAllowSkip ) {
*(float *)(a1 + 408) = (qword_1489F4B78 * 0.001) + fMotdDisplayDelay;
```

Valeurs des réglages dans l’exe :

- [[uMainMenuDelayBeforeAllowSkip]] = 5000
- [[fMotdDisplayDelay]] = 5
