---
type: "fiche"
---
# Comment marche le crochetage

La bonne zone, la zone où la serrure tourne un peu, et la casse de l'épingle.

Système : [[Terminaux, portes et activation]] · Accueil : [[Accueil]]

## En bref

Au début, le jeu tire **au hasard** la position de la bonne zone. Tu ouvres la serrure si ton épingle est dedans. À côté, la serrure tourne un peu : **plus elle tourne loin, plus tu es près**. Si tu forces au mauvais endroit, l'épingle s'use puis casse.

## Étape 1 : la bonne zone

L'épingle peut aller jusqu'à 90° de chaque côté. La bonne zone est toujours entière dans cet espace. Sa taille dépend de la serrure et de ta compétence :

| Serrure | Bonne zone, compétence 0 | Bonne zone, compétence 100 | Zone partielle, compétence 0 | Zone partielle, compétence 100 |
|---|---|---|---|---|
| Facile | 16° | 64° | 45° | 112,5° |
| Moyenne | 12° | 48° | 35° | 87,5° |
| Difficile | 8° | 32° | 25° | 62,5° |
| Très difficile | 4° | 16° | 15° | 37,5° |

## Étape 2 : tourner la serrure

- **Dans la bonne zone** : la serrure tourne à 90° et s'ouvre.
- **Juste à côté**, dans la zone partielle : elle tourne moins, selon la distance au bord de la bonne zone.
- **Plus loin** : elle ne tourne pas du tout.

```text
Rotation = (1 - écart au bord ÷ zone partielle) × 90
```

**Exemple** : serrure moyenne, compétence 50. La bonne zone fait 30° et la zone partielle 61,2°. Si ton épingle est à 10° du bord, la serrure tourne de 75°. Si elle tourne de 45°, tu es à 31° du bord.

## Étape 3 : l'épingle

Elle commence à 100 % et s'use quand tu forces. Elle tient **2 secondes** avec une compétence de 0, et **3 secondes** avec 100. Dans cet exe, la durée est **la même pour toutes les serrures** : les quatre réglages valent 2.

Quand elle casse, le jeu envoie [[BreakLockpickMsg]] au serveur. La nouvelle épingle repart à 100 %, et la bonne zone ne grandit pas : [[fLockpickBrokenPicksMult]] vaut 0.

## Où regarder dans IDA

| Fonction | Ce qu'elle calcule |
|---|---|
| [[sub_142EC9830]] | Prépare la serrure : zones et position au hasard |
| [[sub_142ECB260]] | De combien la serrure tourne |
| [[sub_142ECA560]] | L'usure et la casse de l'épingle |
| [[sub_141586860]] | La taille de la bonne zone |
| [[sub_1415868F0]] | La taille de la zone partielle |
| [[sub_141586960]] | La durée de vie de l'épingle |

Touche **G** dans IDA, puis `0x14…` : par exemple `0x142EC9830`.

## Les réglages à connaître

| Réglage | Valeur | À quoi ça sert |
|---|---|---|
| [[fSweetSpotEasy]] | 80 | Crochetage, serrure facile : taille de la bonne zone |
| [[fSweetSpotAverage]] | 60 | Crochetage, serrure moyenne : taille de la bonne zone |
| [[fSweetSpotHard]] | 40 | Crochetage, serrure difficile : taille de la bonne zone |
| [[fSweetSpotVeryHard]] | 20 | Crochetage, serrure très difficile : taille de la bonne zone |
| [[fLockpickSkillSweetSpotMult]] | 0,006 | Crochetage : bonne zone agrandie par point de compétence |
| [[fLockpickSkillSweetSpotBase]] | 0,2 | Crochetage : taille de la bonne zone avec 0 en compétence |
| [[fLockpickSkillPartialPickMult]] | 0,015 | Crochetage : zone où la serrure tourne un peu, agrandie par point de compétence |
| [[fLockpickBreakApprentice]] | 2 | Crochetage, serrure Apprenti : durée de vie de l'épingle quand on force, en secondes (avant la compétence) |
| [[fLockpickBreakSkillMult]] | 0,005 | Crochetage : durée de vie de l'épingle ajoutée par point de compétence, avant le multiplicateur de la serrure |
| [[fPickMaxAngle]] | 90 | Crochetage : angle maximum de l'épingle de chaque côté, en degrés ; la bonne zone est tirée au hasard dedans |

## Ce qui est sûr ou non

- **Sûr** : les calculs et les valeurs, lus dans `Project76Profile.exe`.
- **Supposé** : la statistique du joueur qui sert de « compétence ». Le code la lit, mais son nom n'est pas dans l'exe.
- **Supposé** : l'usure en secondes. Le code retire 100 ÷ durée, multiplié par une valeur qui ressemble au temps d'une image.
- **Pas testé en jeu** : les atouts, les objets, les courbes chargées par le jeu et le serveur peuvent changer le résultat.
