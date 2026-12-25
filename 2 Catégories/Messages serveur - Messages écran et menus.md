---
type: "catégorie"
elements: 16
---
# Messages serveur - Messages écran et menus

Système : [[Interface et Pip-Boy]]

16 éléments.

- [[ShowHUDMessageMsg]] : Affiche un message à l'écran (Serveur → joueur)
- [[SendOnScreenMsg]] : Affiche un grand message à l'écran (Serveur → joueur)
- [[RequestDisplayMessageBoxOnClient]] : Affiche une boîte de message avec des boutons (Serveur → joueur)
- [[RequestButtonPressOnServer]] : Envoie le bouton choisi dans une boîte de message (Joueur → serveur)
- [[MessageBoxNetwork.DisplayHelpMessageOnClient|MessageBoxNetwork::DisplayHelpMessageOnClient]] : Affiche un message d'aide (Serveur → joueur)
- [[MessageBoxNetwork.UnshowHelpMessageOnClient|MessageBoxNetwork::UnshowHelpMessageOnClient]] : Cache un message d'aide (Serveur → joueur)
- [[MessageBoxNetwork.ResetHelpMessageOnClient|MessageBoxNetwork::ResetHelpMessageOnClient]] : Remet à zéro un message d'aide (Serveur → joueur)
- [[MessageBoxNetwork.ClearHelpMessagesOnClient|MessageBoxNetwork::ClearHelpMessagesOnClient]] : Efface tous les messages d'aide (Serveur → joueur)
- [[ServerForceCloseOpenMenu]] : Oblige à fermer un menu (Serveur → joueur)
- [[DisplayPopupOnLoadReasonsMsg]] : Affiche une fenêtre à l'arrivée en jeu, avec la raison (Serveur → joueur)
- [[PrototypeNetworkedUIEvent]] : Envoie un événement de test à l'interface (supposé) (Les deux sens)
- [[CloseMaintenanceTimerMsg]] : Ferme le compte à rebours de maintenance (Serveur → joueur)
- [[GracefulShutdownMsg]] : Affiche que le serveur va s'arrêter, avec le temps restant (Serveur → joueur)
- [[CreateInputEnableLayerMsg]] : Crée une couche qui bloque ou permet des commandes du joueur (Serveur → joueur)
- [[DestroyInputEnableLayerMsg]] : Supprime cette couche (Serveur → joueur)
- [[EnableEventMsg]] : Permet ou bloque une commande du joueur dans une couche (Serveur → joueur)
