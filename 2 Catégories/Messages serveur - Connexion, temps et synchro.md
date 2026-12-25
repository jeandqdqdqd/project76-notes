---
type: "catégorie"
elements: 12
---
# Messages serveur - Connexion, temps et synchro

Système : [[Réseau et serveur]]

12 éléments.

- [[InitialClientInfoMsg]] : Donne les infos de départ : personnage, heure, lieu et position (Serveur → joueur)
- [[SyncGameTime]] : Règle l'heure du jeu (Serveur → joueur)
- [[SyncGameSecondsPlayed]] : Donne le temps de jeu (Serveur → joueur)
- [[LoadingScreenTimeMsg]] : Envoie la durée de l'écran de chargement (Joueur → serveur)
- [[DisconnectClientRequestMessage]] : Demande à se déconnecter (Joueur → serveur)
- [[ResetPlayerAFKTimerMsg]] : Prévient que le joueur est actif (Joueur → serveur)
- [[WarnPlayerBeforeAFKDisconnectMsg]] : Prévient que le joueur va être déconnecté pour inactivité (Serveur → joueur)
- [[StartLargeDataTransferMsg]] : Annonce l'envoi d'une grosse donnée (Serveur → joueur)
- [[StreamLargeDataTransferMsg]] : Envoie un morceau de cette donnée (Serveur → joueur)
- [[ForceClientActionMsg]] : Oblige le jeu du joueur à faire une action, après un délai (Serveur → joueur)
- [[idNetNetworkDiagnostics]] : Transporte des mesures de la connexion (Joueur → serveur)
- [[ClientSNREventUpdated]] : Envoie une mesure de réactivité du serveur (Joueur → serveur)
