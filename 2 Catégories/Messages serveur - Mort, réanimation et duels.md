---
type: "catégorie"
elements: 12
---
# Messages serveur - Mort, réanimation et duels

Système : [[Combat et armes]]

12 éléments.

- [[Transporting.RequestResurrectFromServerMsg|Transporting::RequestResurrectFromServerMsg]] : Demande à réapparaître après la mort (Joueur → serveur)
- [[Transporting.ApproveResurrectMsg|Transporting::ApproveResurrectMsg]] : Accepte la réapparition et donne l'endroit (Serveur → joueur)
- [[Transporting.DenyResurrectRequestMsg|Transporting::DenyResurrectRequestMsg]] : Refuse la réapparition et donne la raison (Serveur → joueur)
- [[NetPlayerDownMsg]] : Prévient qu'un joueur est à terre (Serveur → joueur)
- [[ReviveTargetMsg]] : Demande à réanimer un joueur (Joueur → serveur)
- [[ExitReviveMsg]] : Prévient que le joueur quitte la réanimation (Joueur → serveur)
- [[KillFeedMessage]] : Affiche qui a tué qui (Serveur → joueur)
- [[PlayerMurderMsg]] : Prévient d'un meurtre entre joueurs (Serveur → joueur)
- [[RequestPlaceBountyMsg]] : Demande à mettre une prime sur un joueur (Joueur → serveur)
- [[PlayerPlacedBountyMsg]] : Prévient qu'une prime a été posée (Serveur → joueur)
- [[ActiveDuelClientMsg]] : Informe le joueur sur un duel (défi, acceptation, mise) (Serveur → joueur)
- [[ActiveDuelServerMsg]] : Envoie une action de duel, comme une revanche (Joueur → serveur)
