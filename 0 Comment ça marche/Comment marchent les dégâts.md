---
type: "fiche"
---
# Comment marchent les dégâts

Le trajet d'un coup, de l'arme jusqu'à la barre de vie.

Système : [[Combat et armes]] · Accueil : [[Accueil]]

## En bref

Le coup part avec les dégâts de l'arme et ses bonus. La **résistance** de la cible en retire ensuite une part, puis le **blocage** s'il y en a un. Un gros coup traverse mieux l'armure que plusieurs petits : c'est la règle la plus importante.

## Étape 1 : le coup au départ

- **Arme** : ses dégâts, multipliés par `fDamageWeaponMult` (1).
- **Force, en mêlée** : +5 % par point. 10 en Force donne +50 %.
- **Mains nues** : un bonus à part, +10 % par point de Force, pour le joueur.

## Étape 2 : la résistance

```text
Part qui passe = (0,15 × dégâts ÷ résistance) ^ 0,365
```

Le résultat reste toujours entre 1 % et 99 %. **Doubler ta résistance ne divise pas les dégâts par deux** : ils baissent d'environ 22 %.

Ce qui passe vraiment, selon le coup et la résistance :

| Dégâts du coup | Résistance 50 | Résistance 100 | Résistance 200 | Résistance 400 |
|---|---|---|---|---|
| 20 | 7,2 (36 %) | 5,6 (28 %) | 4,3 (22 %) | 3,4 (17 %) |
| 50 | 25 (50 %) | 19,4 (39 %) | 15,1 (30 %) | 11,7 (23 %) |
| 100 | 64,4 (64 %) | 50 (50 %) | 38,9 (39 %) | 30,2 (30 %) |
| 300 | 288,7 (96 %) | 224,2 (75 %) | 174 (58 %) | 135,1 (45 %) |

Le calcul est le même pour les dégâts physiques, de feu, de froid, d'énergie, électriques, de radiations et de poison. Chacun a ses propres réglages, mais leurs valeurs sont identiques dans cet exe.

**Exemple** : un coup de 50 contre 100 de résistance.

```text
(0,15 × 50 ÷ 100) ^ 0,365 = 0,389, donc 50 × 0,389 = 19,4 dégâts
```

## Étape 3 : le blocage

Il retire une part de ce qui reste, au plus 100 %. Le détail : [[Blocage avec une arme]].

## Les cas à part

- **Un membre** : ses dégâts suivent la même formule que la résistance, avec leurs propres réglages. Voir [[Dégâts à un membre]].
- **Joueur contre joueur** : les dégâts sont multipliés par 1,5 contre une cible de 250 points de vie, et par 1,8 contre une cible de 350. Voir [[Dégâts joueur contre joueur]].
- **Tomber sur un coup** : c'est sûr au-dessus de 75 % de la vie de base. Voir [[Chance de faire tomber]].
- **Une chute** : rien sous 700 unités de haut pour le joueur, 450 pour un PNJ. Voir [[Dégâts de chute]].

## Où regarder dans IDA

| Fonction | Ce qu'elle calcule |
|---|---|
| [[sub_141577B30]] | La part retirée par la résistance |
| `sub_14157C7A0` | Choisit les coefficients selon le type de dégâts |
| [[sub_1415766C0]] | Les dégâts de l'arme au départ |
| [[sub_142B61F90]] | Applique au coup la résistance, puis le blocage |
| [[sub_14157AD00]] | Les dégâts entre joueurs |
| [[sub_14157C5D0]] | Les dégâts à un membre |

Touche **G** dans IDA, puis `0x14…` : par exemple `0x141577B30`.

## Les réglages à connaître

| Réglage | Valeur | À quoi ça sert |
|---|---|---|
| `fPhysicalDamageFactor` | 0,15 | Dégâts physiques contre la résistance : importance des dégâts (plus grand = la résistance protège moins) |
| `fPhysicalArmorFactor` | 1 | Dégâts physiques contre la résistance : importance de la résistance (plus grand = mieux protégé) |
| `fPhysicalArmorDmgReductionExp` | 0,365 | Dégâts physiques contre la résistance : puissance du calcul dégâts ÷ résistance |
| `fPhysicalMaxDamageReduction` | 0,99 | Dégâts physiques contre la résistance : réduction maximum (0,99 = 99 %) |
| `fPhysicalMinDamageReduction` | 0,01 | Dégâts physiques contre la résistance : réduction minimum (0,01 = 1 %) |
| [[fAVDMeleeDamageMult]] | 0,05 | Dégâts de mêlée ajoutés par point de Force (0,05 = +5 %) |
| `fDamageWeaponMult` | 1 | Multiplie les dégâts de base de toutes les armes |
| `fPlayerMaxBlockResistance` | 100 | Part maximum des dégâts qu'un blocage peut arrêter, en % |
| [[fPVPDamageFactor]] | 1,5 | Joueur contre joueur : multiplie les dégâts à la fin du calcul |
| `bUseNormalizedDamageResistFormula` | 0 | Choisit le calcul de résistance « normalisé », qui ignore la force du coup (1 = oui, 0 = non) |

## Ce qui est sûr ou non

- **Sûr** : les calculs et les valeurs, lus dans `Project76Profile.exe`.
- **Supposé** : l'effet exact de la Force en mêlée. La fonction donne la part, mais je n'ai pas suivi où elle est ajoutée.
- **Autre calcul possible** : `bUseNormalizedDamageResistFormula` remplace la formule de résistance. Il est coupé par défaut.
- **Nuclear Winter** peut utiliser une courbe à la place.
- **Pas testé en jeu** : les atouts, les objets, les courbes chargées par le jeu et le serveur peuvent changer le résultat.
