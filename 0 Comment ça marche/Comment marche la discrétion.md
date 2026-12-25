---
type: "fiche"
---
# Comment marche la discrétion

Pourquoi un PNJ te voit, t'entend, ou passe à côté de toi.

Système : [[Discrétion]] · Accueil : [[Accueil]]

## En bref

Le jeu calcule **deux notes** pour chaque PNJ : une pour la vue, une pour le bruit. Chacune part de **-20**. Si une seule des deux passe **au-dessus de 0**, le PNJ te repère.

Pour rester caché : reste loin, dans l'ombre, accroupi, et ne cours pas.

## Étape 1 : la distance

L'effet de la distance va de 1 (tout près) à 0 (à la limite). La limite est de 4096 unités en intérieur, et 5120 en extérieur.

```text
Effet distance = ((limite - distance) ÷ limite) ^ 2
```

La puissance compte beaucoup : à mi-distance, il ne reste que 25 % de l'effet, et non la moitié.

## Étape 2 : le PNJ contre toi

- **Le PNJ** : 10 avec 0 en Perception, 90 avec 10.
- **Toi** : 0 avec 0 en Agilité, 50 avec 10. **Debout, cette compétence compte pour 0.**

## Étape 3 : la note de vue

Elle monte avec la Perception du PNJ et la lumière sur toi. Elle baisse avec ton bonus d'ombre.

- **Lumière** : elle compte pour 33 % en intérieur et 50 % en extérieur. Il reste toujours 15 points, même dans le noir.
- **Mouvement** : marcher te rend 20 % plus visible. Courir ajoute encore 40 %.
- **Ombre** : elle t'aide seulement si tu es accroupi, et plus du tout quand la lumière atteint 150.
- **Stealth Boy** : il met à zéro toute la partie « lumière ». La Perception du PNJ compte encore.
- **Champ de vision** : un PNJ voit à 95° de chaque côté de son regard.

Le détail du calcul : [[Note de vue]].

## Étape 4 : la note de bruit

- **Les pas** : 12 de base, plus 0,5 par unité de poids de ton équipement. Courir multiplie par 2. Immobile, tu n'en fais pas.
- **Un mur entre vous** : le bruit ne compte plus que pour 40 %.
- **Un bruit d'action**, comme un tir, s'ajoute aux pas.

Le détail du calcul : [[Bruit des mouvements]].

## Exemple

Un PNJ calme avec 5 en Perception, à 1024 unités, en intérieur. Tu as 10 en Agilité, 30 de poids d'équipement, et une lumière de 50.

| Ce que tu fais | Note de vue | Note de bruit | Résultat |
|---|---|---|---|
| Accroupi, immobile | -4,9 | -20 | caché |
| Accroupi, en marchant | -1,3 | -7,9 | caché |
| Accroupi, en courant | 5,7 | 7,3 | **repéré** |
| Debout, immobile | 11,8 | -16 | **repéré** |
| Debout, en marchant | 15,3 | -0,9 | **repéré** |

Dans le premier cas, en détail : effet distance 0,56, compétence du PNJ 50, lumière reçue 31,5, bonus d'ombre 16,7.

```text
-20 + 0,5625 × 50 × 0,5 - 16,67 + 0,5625 × 31,5 = -4,9
```

## Où regarder dans IDA

| Fonction | Ce qu'elle calcule |
|---|---|
| [[sub_141573B00]] | Les deux notes, vue et bruit |
| [[sub_141573910]] | Les mêmes notes pour un bruit précis dans le monde |
| [[sub_1415736E0]] | L'effet de la distance, avec la taille et le vol |
| [[sub_142905820]] | Compare les notes et décide si le PNJ te repère |

Touche **G** dans IDA, puis `0x14…` : par exemple `0x141573B00`.

## Les réglages à connaître

| Réglage | Valeur | À quoi ça sert |
|---|---|---|
| [[fSneakVisualBaseValue]] | -20 | Discrétion, vue : note de départ (négatif = il faut être assez visible pour être repéré) |
| [[fSneakSoundBaseValue]] | -20 | Discrétion, bruit : note de départ (négatif = il faut du bruit pour être repéré) |
| [[fSneakMaxDistance]] | 4096 | Discrétion : distance de détection maximum en intérieur, en unités du jeu |
| [[fSneakAgilitySkillMax]] | 50 | Discrétion : compétence du personnage accroupi avec 10 en Agilité |
| [[fSneakPerceptionSkillMax]] | 90 | Discrétion : capacité à repérer d'un PNJ avec 10 en Perception |
| [[fSneakLightMult]] | 0,33 | Discrétion, vue : importance de la lumière en intérieur |
| [[iLightLevelMax]] | 150 | Discrétion, vue : lumière maximum prise en compte ; au-dessus, l'ombre n'aide plus |
| [[fSneakRunningMult]] | 2 | Discrétion, bruit : multiplie le bruit de pas quand on court |
| [[fSneakEquippedWeightMult]] | 0,5 | Discrétion, bruit : hausse du bruit de pas selon le poids de l'équipement |
| [[fSneakSoundLosMult]] | 0,4 | Discrétion, bruit : part du bruit entendue sans ligne de vue directe (0,4 = 40 %) |
| `fSneakStealthBoyMult` | 0 | Discrétion : visibilité restante avec un Stealth Boy (0 = la lumière ne te trahit plus) |

## Ce qui est sûr ou non

- **Sûr** : les calculs et les valeurs, lus dans `Project76Profile.exe`.
- **Supposé** : quelle case du calcul est la lumière, le poids ou l'Agilité. Je l'ai déduit du nom des réglages.
- **Simplifié** : l'exemple ignore les atouts, la taille du personnage et l'invisibilité.
- **Pas testé en jeu** : les atouts, les objets, les courbes chargées par le jeu et le serveur peuvent changer le résultat.
