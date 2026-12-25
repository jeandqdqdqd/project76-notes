---
type: "catégorie"
elements: 17
---
# Messages serveur - Dialogues et holobandes

Système : [[Quêtes et dialogues]]

17 éléments.

- [[DialogueNetworkRM.StartPlayerDialogueActionMessage|DialogueNetworkRM::StartPlayerDialogueActionMessage]] : Commence un dialogue et donne les choix de réponse (Serveur → joueur)
- [[DialogueNetworkRM.EndPlayerDialogueMessage|DialogueNetworkRM::EndPlayerDialogueMessage]] : Termine le dialogue (Serveur → joueur)
- [[DialogueNetworkRM.SendPlayerDialogueChoiceMessage|DialogueNetworkRM::SendPlayerDialogueChoiceMessage]] : Envoie la réponse choisie (Joueur → serveur)
- [[DialogueNetworkRM.RequestExitPlayerDialogueScene|DialogueNetworkRM::RequestExitPlayerDialogueScene]] : Demande à quitter le dialogue (Joueur → serveur)
- [[DialogueNetworkRM.PlayerRequestDialogueSkip|DialogueNetworkRM::PlayerRequestDialogueSkip]] : Demande à passer une réplique (Joueur → serveur)
- [[DialogueNetworkRM.SkipDialogueMsg|DialogueNetworkRM::SkipDialogueMsg]] : Passe la réplique d'un personnage (Serveur → joueur)
- [[DialogueNetworkRM.SayTopicInfoMessage|DialogueNetworkRM::SayTopicInfoMessage]] : Fait dire une réplique à un personnage (Serveur → joueur)
- [[DialogueNetworkRM.SayInPlayersHeadMessage|DialogueNetworkRM::SayInPlayersHeadMessage]] : Joue une réplique que seul le joueur entend (Serveur → joueur)
- [[DialogueNetworkRM.DialogueCameraMovementMsg|DialogueNetworkRM::DialogueCameraMovementMsg]] : Tourne la caméra vers une cible pendant le dialogue (Serveur → joueur)
- [[DialogueNetworkRM.SetScriptHeadTrackTargetDialogueMessage|DialogueNetworkRM::SetScriptHeadTrackTargetDialogueMessage]] : Fait regarder une cible par un personnage (Serveur → joueur)
- [[DialogueNetworkRM.SetActorInPrivateSceneDialogueMessage|DialogueNetworkRM::SetActorInPrivateSceneDialogueMessage]] : Place un personnage dans une scène privée ou l'en retire (Serveur → joueur)
- [[DialogueNetworkRM.RequestPlayerDialogueSceneHistoryMsg|DialogueNetworkRM::RequestPlayerDialogueSceneHistoryMsg]] : Demande l'historique du dialogue d'un joueur (Joueur → serveur)
- [[DialogueNetworkRM.PartyViewConversationEventMsg|DialogueNetworkRM::PartyViewConversationEventMsg]] : Montre à l'équipe une réplique du dialogue (Serveur → joueur)
- [[DialogueNetworkRM.PartyViewBulkConversationEventMsg|DialogueNetworkRM::PartyViewBulkConversationEventMsg]] : Montre à l'équipe tout l'historique du dialogue (Serveur → joueur)
- [[DialogueNetworkRM.PlayStopHolotapeMessage|DialogueNetworkRM::PlayStopHolotapeMessage]] : Demande à lire ou arrêter une holobande (Joueur → serveur)
- [[DialogueNetworkRM.AckHolotapeMessage|DialogueNetworkRM::AckHolotapeMessage]] : Répond à la demande de lecture d'une holobande (Serveur → joueur)
- [[StopDialogueMsg]] : Arrête les dialogues de certains personnages (Serveur → joueur)
