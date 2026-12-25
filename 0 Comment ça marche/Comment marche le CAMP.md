---
type: "fiche"
---
# Comment marche le CAMP

Le prix du déplacement, la zone, le budget et les fils électriques.

Système : [[CAMP et atelier]] · Accueil : [[Accueil]]

## En bref

Chaque objet posé prend une place dans le **budget**. Un objet simple coûte peu, un personnage coûte beaucoup. La hauteur de construction et la longueur des fils ont aussi leurs limites.

## Déplacer le C.A.M.P.

Le prix de base est de **10 capsules**. Le jeu prévoit une hausse si tu redéplaces ton C.A.M.P. moins de 10 minutes après. Mais son multiplicateur vaut 1 dans cet exe, donc **elle ne change rien**.

C'est gratuit dans Nuclear Winter, ou si une certaine statistique du joueur est au-dessus de 0. Voir [[Déplacer le CAMP]].

## La zone de construction

- **Hauteur** : 1152 unités vers le haut et vers le bas, si la zone n'a pas sa propre hauteur.
- **Bord affiché** : il monte à 128 unités seulement. D'après ces valeurs, la zone monte donc plus haut que le bord que tu vois.

## Le budget

Le jeu additionne le prix de chaque objet :

| Objet | Calcul | Prix |
|---|---|---|
| Objet simple | 1 | **1** |
| Objet qui éclaire | 1 + 1 | **2** |
| Objet qui change la marche des PNJ | 1 + 2 | **3** |
| Personnage | 1 + 9 | **10** |
| Fil électrique | minimum | **0,25** |

Un personnage prend donc autant de place que 10 objets simples. Un objet peut aussi avoir son propre multiplicateur dans les données du jeu.

Un objet exposé dans une vitrine a encore un autre calcul : [[Budget d'une arme exposée]].

## Les fils électriques

Un fil peut faire au maximum **1100 unités**, en ligne droite entre les deux points. Plus il est long, plus il pend :

| Longueur | Mou |
|---|---|
| 110 | 0,051 |
| 550 | 0,075 |
| 1100 | 0,15 |

## La production

Un objet qui produit a une durée en heures dans les données du jeu. Le code la multiplie par 60 × 60 pour l'avoir en secondes. Voir [[Durée de production]].

## Où regarder dans IDA

| Fonction | Ce qu'elle calcule |
|---|---|
| [[sub_140EBBA10]] | Le prix d'un objet dans le budget |
| [[sub_140E7D3A0]] | La zone : hauteur, rayon et bord |
| [[sub_141587050]] | Le prix du déplacement |
| [[sub_140ECF1B0]] | La longueur maximum d'un fil |
| [[sub_140E24800]] | Le mou d'un fil |
| [[sub_140E7CA40]] | La durée de production |

Touche **G** dans IDA, puis `0x14…` : par exemple `0x140EBBA10`.

## Les réglages à connaître

| Réglage | Valeur | À quoi ça sert |
|---|---|---|
| [[fMoveCampCost]] | 10 | Prix de base pour déplacer le C.A.M.P., en capsules (une courbe peut le remplacer) |
| [[fMoveCampCostPenaltyMultiplier]] | 1 | Multiplie le prix si le C.A.M.P. est déplacé à nouveau trop tôt |
| [[fMoveCampCostPenaltyDurationInSeconds]] | 600 | Durée pendant laquelle redéplacer le C.A.M.P. coûte plus cher, en secondes |
| [[fWorkshopBuildHeight]] | 1152 | Atelier : hauteur de construction, vers le haut et vers le bas, quand la zone n'a pas la sienne |
| [[fWorkshopVisibleBorderHeight]] | 128 | Atelier : hauteur du bord vert affiché, au-dessus de l'atelier |
| [[fWorkshopBudgetBaseCost]] | 1 | Budget de construction : prix de base de chaque objet |
| [[fWorkshopBudgetCategoryActor]] | 9 | Budget de construction : prix ajouté pour un personnage ou un objet du même genre |
| [[fWorkshopBudgetLightCost]] | 1 | Budget de construction : prix ajouté pour un objet qui éclaire (supposé) |
| [[fWorkshopBudgetCategoryNavmesh]] | 2 | Budget de construction : prix ajouté si l'objet change la zone de marche des PNJ |
| [[fWorkshopWireMaxLength]] | 1100 | Atelier : longueur de fil électrique à laquelle le mou est au maximum, en unités du jeu |

## Ce qui est sûr ou non

- **Sûr** : les calculs et les valeurs, lus dans `Project76Profile.exe`.
- **Pas trouvé** : le budget maximum d'un C.A.M.P. Je ne sais pas s'il vient du serveur ou des données du jeu.
- **Supposé** : la case « objet qui éclaire ». Le code cherche un type de composant que je n'ai pas identifié avec certitude.
- **Une courbe peut remplacer** le prix du déplacement.
- **Pas testé en jeu** : les atouts, les objets, les courbes chargées par le jeu et le serveur peuvent changer le résultat.
