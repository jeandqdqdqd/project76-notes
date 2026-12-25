---
type: "fonction IDA"
adresse: "0x140CF7BA0"
cheat_engine: "Project76Profile.exe+CF7BA0"
categorie: "Armes"
reglages: 2
explique: "Non"
---
# sub\_140CF7BA0

- IDA : `0x140CF7BA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+CF7BA0`
- Catégorie supposée : Armes

## Réglages lus

- `fDangerousObjectExplosionDamage`
- [[fDangerousObjectExplosionRadius]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( v5 != 0 && *(float *)(v5 + 380) >= fDangerousObjectExplosionRadius ) {
```

Valeurs des réglages dans l’exe :

- [[fDangerousObjectExplosionRadius]] = 100
