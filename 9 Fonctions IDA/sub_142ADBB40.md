---
type: "fonction IDA"
adresse: "0x142ADBB40"
cheat_engine: "Project76Profile.exe+2ADBB40"
categorie: "Commandes"
reglages: 1
explique: "Non"
---
# sub\_142ADBB40

- IDA : `0x142ADBB40` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2ADBB40`
- Catégorie supposée : Commandes

## Réglages lus

- [[fGamepadLookMaxRotationSpring|fGamepadLookMaxRotationSpring:Controls]]

## Appelle les formules

- [[Courbe du stick]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(_DWORD *)(a1 + 64) = fGamepadLookMaxRotationSpring;
```

Valeurs des réglages dans l’exe :

- [[fGamepadLookMaxRotationSpring]] = 20
