---
type: "formule"
role: "Plus la cible est loin du centre de l'écran, plus la caméra la rejoint vite."
calcul: "(fVATSAimSpringMax - fVATSAimSpringMin) × MAX(Écart écran - fVATSAimSpringScreenDeadzone × 0,5 ; 0) + fVATSAimSpringMin"
categorie: "VATS"
certitude: "noms supposés"
---
# Vitesse de la caméra de visée

Système : [[VATS]] · Catégorie : [[Formules - VATS]]

Plus la cible est loin du centre de l'écran, plus la caméra la rejoint vite.

```text
(fVATSAimSpringMax - fVATSAimSpringMin) × MAX(Écart écran - fVATSAimSpringScreenDeadzone × 0,5 ; 0) + fVATSAimSpringMin
```

- Exemple : Écart écran = 0,3
- Résultat : **100,0**
- Certitude : noms supposés
- Fonction : [[sub_142416630]]
- Cheat Engine : `Project76Profile.exe+2416630`
- Appelée par : `sub_142413690`

## Réglages utilisés

- [[fVATSAimSpringMax]] = 400
- [[fVATSAimSpringMin]] = 0
- [[fVATSAimSpringScreenDeadzone]] = 0,1
