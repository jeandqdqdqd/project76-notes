---
type: "fiche"
---
# Comment marche la persuasion

La chance de réussir un choix de dialogue avec le Charisme.

Système : [[Quêtes et dialogues]] · Accueil : [[Accueil]]

## En bref

Chaque point de Charisme ajoute **15 %**, quelle que soit la difficulté. Ce qui change, c'est le point de départ. La chance reste toujours entre 5 % et 100 %.

## Le calcul

```text
Chance = 15 × Charisme + départ
```

- **Facile** : départ -35. Réussite sûre à partir de 9 en Charisme.
- **Moyen** : départ -50. Réussite sûre à partir de 10.
- **Difficile** : départ -65. Réussite sûre à partir de 11.

## Exemples

| Charisme | Facile | Moyen | Difficile |
|---|---|---|---|
| 1 | 5 % | 5 % | 5 % |
| 3 | 10 % | 5 % | 5 % |
| 4 | 25 % | 10 % | 5 % |
| 5 | 40 % | 25 % | 10 % |
| 6 | 55 % | 40 % | 25 % |
| 8 | 85 % | 70 % | 55 % |
| 9 | 100 % | 85 % | 70 % |
| 10 | 100 % | 100 % | 85 % |
| 11 | 100 % | 100 % | 100 % |
| 15 | 100 % | 100 % | 100 % |

Entre facile et difficile, il y a toujours **2 points de Charisme** d'écart : 6 en facile donne la même chance que 8 en difficile. Seules les limites de 5 % et 100 % cassent cette règle.

Des atouts peuvent encore changer la chance après ce calcul.

## Et le commerce ?

Le Charisme sert aussi aux prix, avec un autre calcul : voir [[Prix d'achat]] et [[Prix de vente]]. Avec 10 en Charisme, tu achètes à 2 fois la valeur d'un objet, contre 3,5 fois avec 0.

## Où regarder dans IDA

| Fonction | Ce qu'elle calcule |
|---|---|
| [[sub_1415744D0]] | La chance de persuasion |
| [[sub_1415747A0]] | Les prix d'achat et de vente |

Touche **G** dans IDA, puis `0x14…` : par exemple `0x1415744D0`.

## Les réglages à connaître

| Réglage | Valeur | À quoi ça sert |
|---|---|---|
| [[fAVDCharismaMultEasy]] | 15 | Persuasion facile : chance ajoutée par point de Charisme, en % |
| [[fAVDCharismaBaseEasy]] | -35 | Persuasion facile : chance de départ avec 0 en Charisme, en % |
| [[fAVDCharismaMultMedium]] | 15 | Persuasion moyenne : chance ajoutée par point de Charisme, en % |
| [[fAVDCharismaBaseMedium]] | -50 | Persuasion moyenne : chance de départ avec 0 en Charisme, en % |
| [[fAVDCharismaMultHard]] | 15 | Persuasion difficile : chance ajoutée par point de Charisme, en % |
| [[fAVDCharismaBaseHard]] | -65 | Persuasion difficile : chance de départ avec 0 en Charisme, en % |
| `fAVDCharismaMin` | 5 | Persuasion : chance minimum, avant les atouts, en % |
| `fAVDCharismaMax` | 100 | Persuasion : chance maximum, avant les atouts, en % |

## Ce qui est sûr ou non

- **Sûr** : les calculs et les valeurs, lus dans `Project76Profile.exe`.
- **Supposé** : que cette fonction serve bien à tous les choix de dialogue. Aucun appel direct n'a été trouvé dans l'exe.
- **Une courbe peut remplacer** le calcul des prix.
- **Pas testé en jeu** : les atouts, les objets, les courbes chargées par le jeu et le serveur peuvent changer le résultat.
