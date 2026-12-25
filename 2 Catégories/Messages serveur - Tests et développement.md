---
type: "catégorie"
elements: 18
---
# Messages serveur - Tests et développement

Système : [[Réseau et serveur]]

18 éléments.

- [[RequestConsoleCommandMsg]] : Demande à lancer une commande de console sur le serveur (Joueur → serveur)
- [[DebugConnectionCommandMsg]] : Envoie une commande de test de connexion (Joueur → serveur)
- [[DebugConnectionClientCommandMsg]] : Lance une commande de test de connexion chez le joueur (Serveur → joueur)
- [[DebugGameplayAutoTestComplete]] : Prévient qu'un test automatique est fini (Joueur → serveur)
- [[DebugPrintClientConsoleMessage]] : Écrit un texte dans la console du joueur (Serveur → joueur)
- [[DebugSetClientConsoleTarget]] : Choisit la cible de la console du joueur (Serveur → joueur)
- [[DebugSetServerConsoleTarget]] : Choisit la cible de la console du serveur (Joueur → serveur)
- [[DrawNPCSpawningDebugGeoMsg]] : Dessine les points d'apparition des PNJ, pour les tests (Serveur → joueur)
- [[DumpActorInfoToLog]] : Écrit les infos d'un personnage dans le journal (Serveur → joueur)
- [[GetFullyEnabledActorCountOnServerMsg]] : Demande le nombre de personnages actifs sur le serveur (Joueur → serveur)
- [[GetFullyEnabledActorResponseMsg]] : Donne ce nombre (Serveur → joueur)
- [[HotloadPluginCompleteMessage]] : Prévient que les données du jeu ont été rechargées (Joueur → serveur)
- [[AutomatedTesting.QueueBatchedConsoleCommand|AutomatedTesting::QueueBatchedConsoleCommand]] : Ajoute une commande de console à une liste de test (Joueur → serveur)
- [[AutomatedTesting.ExecuteBatchedConsoleCommands|AutomatedTesting::ExecuteBatchedConsoleCommands]] : Lance les commandes de cette liste (Joueur → serveur)
- [[AutomatedTesting.RequestExecutionIndex|AutomatedTesting::RequestExecutionIndex]] : Demande où en est la liste (Joueur → serveur)
- [[AutomatedTesting.ExecutionIndexResponse|AutomatedTesting::ExecutionIndexResponse]] : Dit où en est la liste (Serveur → joueur)
- [[AutomatedTesting.RequestQuestAlias|AutomatedTesting::RequestQuestAlias]] : Demande l'objet lié à un alias de quête (Joueur → serveur)
- [[AutomatedTesting.QuestAliasResponse|AutomatedTesting::QuestAliasResponse]] : Donne l'objet lié à cet alias (Serveur → joueur)
