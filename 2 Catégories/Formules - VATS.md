---
type: "catégorie"
elements: 8
---
# Formules - VATS

Système : [[VATS]]

8 éléments.

- [[Chance de toucher]] : Le cœur du VATS pour une arme à distance : arme × visibilité × membre × distance. Des perks modifient ensuite le résultat. « Terme distance » vient des deux lignes suivantes.
- [[Chance de toucher . terme distance|Chance de toucher : terme distance]] : Baisse avec la distance, sans descendre sous le minimum.
- [[Chance de toucher . bonus de près|Chance de toucher : bonus de près]] : S'ajoute au terme distance. Plus l'arme est précise, plus le bonus va loin.
- [[Charge critique par tir]] : Remplissage de la barre de critique. Si le jeu a chargé une courbe, elle remplace ce calcul.
- [[Tirs pour un critique]] : Déduit : limite divisée par la charge d'un tir. Arrondis au nombre supérieur. fVATSCriticalChargeLimit est lu dans une autre fonction (sub\_14241BC80).
- [[Coût d'une attaque de mêlée puissante]] : Coût en PA dans le VATS.
- [[Vitesse de la caméra de visée]] : Plus la cible est loin du centre de l'écran, plus la caméra la rejoint vite.
- [[Cible assez visible]] : Il faut plus de pixels visibles que ce résultat pour que la cible compte comme visible.
