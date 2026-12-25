---
type: "catégorie"
elements: 13
---
# Messages serveur - Sons, musique et image

Système : [[Son et voix]]

13 éléments.

- [[PlaySoundMsg]] : Joue un son sur un personnage ou un objet (Serveur → joueur)
- [[PlaySoundAtLocationMsg]] : Joue un son à une position (Serveur → joueur)
- [[PlayDistantSoundMsg]] : Joue un son lointain (Serveur → joueur)
- [[PlayDistantLoopingSoundMsg]] : Commence un son lointain en boucle, comme des tirs (Serveur → joueur)
- [[RefreshDistantLoopingSoundMsg]] : Prolonge un son lointain en boucle (Serveur → joueur)
- [[StopDistantLoopingMsg]] : Arrête un son lointain en boucle (Serveur → joueur)
- [[RequestPlaySoundForNearbyPlayersMsg]] : Demande à jouer un son pour les joueurs proches (Joueur → serveur)
- [[AddMusicTypeOnClient]] : Ajoute une musique (Serveur → joueur)
- [[RemoveMusicTypeOnClient]] : Retire une musique (Serveur → joueur)
- [[ApplyCategorySnapshotOnClient]] : Applique un mélange de volumes sonores (Serveur → joueur)
- [[RemoveCategorySnapshotOnClient]] : Retire un mélange de volumes sonores (Serveur → joueur)
- [[ApplyIMODMsg]] : Applique un effet d'image à l'écran (flou, couleur…) (Serveur → joueur)
- [[Sync3rdPersonCameraStateMsg]] : Prévient si la caméra est en troisième personne (Les deux sens)
