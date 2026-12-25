---
type: "catégorie"
elements: 21
---
# Messages serveur - Quêtes, défis et saisons

Système : [[Quêtes et dialogues]]

21 éléments.

- [[TESQuestEvent.EventMsg|TESQuestEvent::EventMsg]] : Prévient d'un événement de quête (Serveur → joueur)
- [[TESQuestInstanceEvent.EventMsg|TESQuestInstanceEvent::EventMsg]] : Prévient d'un événement sur une quête en cours (Serveur → joueur)
- [[BGSQuestObjectiveInstanceEvent.BatchedEventMsg|BGSQuestObjectiveInstanceEvent::BatchedEventMsg]] : Prévient de changements d'objectifs de quête (Serveur → joueur)
- [[BGSQuestObjectiveTimingsMsg]] : Envoie le temps mis à afficher un objectif de quête (Joueur → serveur)
- [[ClientQuestActionRequestMsg]] : Demande une action sur une quête (Joueur → serveur)
- [[FailedToStartQuest]] : Explique pourquoi une quête n'a pas démarré (Serveur → joueur)
- [[QuestFailedToStartMsg]] : Prévient qu'une quête n'a pas démarré (Serveur → joueur)
- [[PlayerQuestAutoTrackMsg]] : Envoie les choix de suivi automatique des quêtes (Joueur → serveur)
- [[BroadcastDisplayedSharedQuestsMsg]] : Donne les quêtes partagées affichées (Serveur → joueur)
- [[RequestStartDailyContentMsg]] : Demande à lancer une opération quotidienne (Joueur → serveur)
- [[TeammateStartedDailyContentMsg]] : Prévient qu'un coéquipier a lancé une opération quotidienne (Serveur → joueur)
- [[DailyContentResetMsg]] : Prévient que le contenu quotidien est remis à zéro (Serveur → joueur)
- [[RequestStartExpeditionMsg]] : Demande à lancer une expédition (Joueur → serveur)
- [[RequestStartExpeditionResponseMsg]] : Dit si l'expédition peut commencer (Serveur → joueur)
- [[ChallengePassXPIncrementedMsg]] : Prévient d'un gain d'expérience de saison (Serveur → joueur)
- [[SeasonRankUpPurchasedMsg]] : Prévient qu'un rang de saison a été acheté (Joueur → serveur)
- [[ModifyStatChallengeMsg]] : Fait avancer une statistique de défi (Joueur → serveur)
- [[RequestBackCreditChallengesMsg]] : Demande à valider des défis déjà remplis (Joueur → serveur)
- [[AwardAchievementMsg]] : Donne un succès (Serveur → joueur)
- [[ShowInsufficientOveerseerRankMsg]] : Prévient que le rang de Superviseur est trop bas (Serveur → joueur)
- [[RequestSetTutorialViewedMsg]] : Marque un tutoriel comme vu (Joueur → serveur)
