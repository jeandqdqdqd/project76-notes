---
type: "fiche"
---
# Comment marche le VATS

D'où vient le pourcentage affiché, et comment se charge un critique.

Système : [[VATS]] · Accueil : [[Accueil]]

## En bref

Pour une arme à distance, la chance de toucher est **cinq nombres multipliés entre eux** : arme et Perception, bras, visibilité, membre visé, distance. Comme tout est multiplié, **un seul mauvais nombre fait tout baisser**. Si le membre est totalement caché, la chance est de 0.

## La chance de toucher, étape par étape

```text
Chance = (arme + Perception) × bras × visibilité × membre × distance
```

1. **Arme et Perception** : 0,004 par point de Perception, plus 0,03 × précision de l'arme, plus 0,05.
2. **Bras** : 1 avec deux bras en bon état, 0,6 avec un bras blessé, 0,2 avec les deux.
3. **Visibilité** : un membre visible à 80 % compte déjà comme entièrement visible.
4. **Membre** : 0,075 × la valeur propre au membre. Elle vient des données du jeu.
5. **Distance** : elle baisse jusqu'à 1,25 fois la portée de l'arme. De très près, un bonus s'ajoute, plus grand avec une arme précise.

Le détail : [[Chance de toucher]], [[Chance de toucher . terme distance]], [[Chance de toucher . bonus de près]].

## Exemple

Perception 10, précision de l'arme 0,7, membre entièrement visible de valeur 50, cible à 1 000 unités, portée 2 000, dispersion 5°.

```text
0,111 × 1 × 1 × 3,75 × 1,85 = 0,77, soit 77 %
```

| Ce qui change | Chance |
|---|---|
| Situation de départ | 77 % |
| Perception 5 au lieu de 10 | 63 % |
| Un bras blessé | 46 % |
| Deux bras blessés | 15 % |
| Membre visible à 40 % | 39 % |
| Cible à 200 unités | 100 % |
| Cible à 2 000 unités | 27 % |
| Cible à 3 000 unités | 8 % |

## Au corps à corps

C'est tout autre chose : jusqu'à 400 unités, la chance est la précision fixe [[fVATSMeleeChanceToHit]], soit 100 %. Plus loin, elle est de 0. Des atouts peuvent changer cette distance.

## Le coup critique

Chaque tir remplit la barre : 5 de base, plus 1,5 par point de Chance. Il faut 100.

| Chance (S.P.E.C.I.A.L.) | Charge par tir | Tirs pour un critique |
|---|---|---|
| 1 | 6,5 | 16 |
| 5 | 12,5 | 8 |
| 10 | 20 | 5 |
| 15 | 27,5 | 4 |

## Où regarder dans IDA

| Fonction | Ce qu'elle calcule |
|---|---|
| [[sub_141579320]] | La chance de toucher, à distance et au corps à corps |
| [[sub_141577200]] | La précision de l'arme |
| [[sub_141586D80]] | La charge du critique |
| `sub_141AF42A0` | Le nombre de tirs par action |

Touche **G** dans IDA, puis `0x14…` : par exemple `0x141579320`.

## Les réglages à connaître

| Réglage | Valeur | À quoi ça sert |
|---|---|---|
| [[fVATSChancePerceptionMultiplier]] | 0,004 | VATS : chance de toucher ajoutée par point de Perception |
| [[fVATSChanceWeaponBaseMultiplier]] | 0,03 | VATS : importance de la précision de l'arme dans la chance de toucher |
| [[fVATSChanceWeaponDistanceMultiplier]] | 1,25 | VATS : multiplie la portée de l'arme pour calculer la perte due à la distance (plus grand = on touche de plus loin) |
| [[fVATSChanceDistanceMultiplier]] | 3 | VATS : importance de la distance dans la chance de toucher |
| [[fVATSChancePartVisibilityMax]] | 0,8 | VATS : part visible du membre à partir de laquelle il compte comme entièrement visible |
| [[fVATSChanceArmConditionMult]] | 0,8 | VATS : part de la chance de toucher qui dépend de l'état des bras (chaque bras blessé en retire la moitié) |
| [[fVATSMeleeMaxDistance]] | 400 | VATS au corps à corps : au-delà de cette distance, la chance de toucher est de 0 (des atouts peuvent la changer) |
| [[fVATSCriticalChargeBase]] | 5 | Charge du critique gagnée par tir, avant la Chance |
| [[fVATSCriticalChargeMult]] | 1,5 | Charge du critique gagnée par tir et par point de Chance (ignoré si le jeu a chargé une courbe) |
| [[uVATSNumAutoShots]] | 3 | VATS : nombre de tirs par action avec une arme automatique |

## Ce qui est sûr ou non

- **Sûr** : les calculs et les valeurs, lus dans `Project76Profile.exe`.
- **Supposé** : que la valeur du membre dans l'exemple soit 50. C'est un choix pour montrer le calcul.
- **Attention** : [[fVATSMaxChance]] (95) existe, mais aucune fonction qui le lit n'a été trouvée. Ce calcul, lui, s'arrête à 100 %.
- **Une courbe peut remplacer** la part de la Chance dans la charge du critique.
- **Pas testé en jeu** : les atouts, les objets, les courbes chargées par le jeu et le serveur peuvent changer le résultat.
