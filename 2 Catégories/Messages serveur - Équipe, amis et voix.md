---
type: "catégorie"
elements: 11
---
# Messages serveur - Équipe, amis et voix

Système : [[Réseau et serveur]]

11 éléments.

- [[PlayerLobbyMembershipChangedMsg]] : Prévient que le joueur a changé d'équipe (Joueur → serveur)
- [[UpdateLobbyLeaderMsg]] : Prévient d'un nouveau chef d'équipe (Joueur → serveur)
- [[SetupFriendshipLinksMsg]] : Envoie les amis présents (Joueur → serveur)
- [[RemoveFriendshipLinkMsg]] : Retire des amis de cette liste (Joueur → serveur)
- [[SetupBlockLinksMsg]] : Envoie les joueurs bloqués présents (Joueur → serveur)
- [[RemoveBlockLinkMsg]] : Retire un joueur bloqué de cette liste (Joueur → serveur)
- [[VoiceChatDataMsg]] : Transporte la voix d'un joueur (Serveur → joueur)
- [[VoiceChatStatusMsg]] : Indique si un joueur a un micro (Serveur → joueur)
- [[RequestVivoxToken]] : Demande l'accès au service de voix Vivox (Joueur → serveur)
- [[VivoxConnectionReportMsg]] : Signale l'état de la connexion à Vivox (Joueur → serveur)
- [[AvatarChangedMsg]] : Prévient que l'image du joueur a changé (Joueur → serveur)
