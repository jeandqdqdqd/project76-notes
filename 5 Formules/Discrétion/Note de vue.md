---
type: "formule"
role: "Assemble les lignes du dessus, taille normale. Avec un Stealth Boy, la partie lumière est multipliée par fSneakStealthBoyMult."
calcul: "fSneakVisualBaseValue + Effet distance × Compétence perception × fSneakSkillMult - Bonus ombre + (1 + Bouge × fSneakLightMoveMult + Court × fSneakLightRunMult) × Effet distance × Lumière reçue × (100 - Invisibilité) × 0,01 × fSneakDetectionSizeNormal × fSneakLargeActorDistanceMult"
categorie: "Discrétion"
certitude: "noms supposés"
---
# Note de vue

Système : [[Discrétion]] · Catégorie : [[Formules - Discrétion]]

Assemble les lignes du dessus, taille normale. Avec un Stealth Boy, la partie lumière est multipliée par fSneakStealthBoyMult.

```text
fSneakVisualBaseValue + Effet distance × Compétence perception × fSneakSkillMult - Bonus ombre + (1 + Bouge × fSneakLightMoveMult + Court × fSneakLightRunMult) × Effet distance × Lumière reçue × (100 - Invisibilité) × 0,01 × fSneakDetectionSizeNormal × fSneakLargeActorDistanceMult
```

- Exemple : Effet distance = 0,56, Compétence perception = 50, Bonus ombre = 10, Bouge = 1, Court = 0, Lumière reçue = 48, Invisibilité = 0
- Résultat : **16,256**
- Certitude : noms supposés
- Fonction : [[sub_141573B00]]
- Cheat Engine : `Project76Profile.exe+1573B00`
- Appelée par : `sub_1428FC850`<br>[[sub_1428FC900]]<br>`sub_1428FC9F0`<br>[[sub_142905820]]

## Réglages utilisés

- [[fSneakVisualBaseValue]] = -20
- [[fSneakSkillMult]] = 0,5
- [[fSneakLightMoveMult]] = 0,2
- [[fSneakLightRunMult]] = 0,4
- [[fSneakDetectionSizeNormal]] = 1
- [[fSneakLargeActorDistanceMult]] = 1
