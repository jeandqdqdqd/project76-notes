---
type: "catégorie"
elements: 21
---
# Messages serveur - Terminaux, piratage et serrures

Système : [[Terminaux, portes et activation]]

21 éléments.

- [[TerminalNet.RequestServerEvalMessage|TerminalNet::RequestServerEvalMessage]] : Demande le contenu d'un menu de terminal (Joueur → serveur)
- [[TerminalNet.ServerEvalResultsMessage|TerminalNet::ServerEvalResultsMessage]] : Donne le contenu d'un menu de terminal (Serveur → joueur)
- [[TerminalNet.RequestServerResultsAction|TerminalNet::RequestServerResultsAction]] : Demande à lancer un choix du terminal (Joueur → serveur)
- [[TerminalNet.ServerFragmentDoneMessage|TerminalNet::ServerFragmentDoneMessage]] : Prévient que l'action du terminal est finie (Serveur → joueur)
- [[TerminalNet.RequestLoadHolotapeMessage|TerminalNet::RequestLoadHolotapeMessage]] : Demande à mettre une holobande dans le terminal (Joueur → serveur)
- [[TerminalNet.RequestTakePreloadedHolotapeMessage|TerminalNet::RequestTakePreloadedHolotapeMessage]] : Demande à prendre l'holobande déjà dans le terminal (Joueur → serveur)
- [[TerminalNet.NotifyTerminalCloseMessage|TerminalNet::NotifyTerminalCloseMessage]] : Prévient que le joueur ferme le terminal (Joueur → serveur)
- [[HackingGameNet.GameStateMessage|HackingGameNet::GameStateMessage]] : Donne les mots et le nombre d'essais du piratage (Serveur → joueur)
- [[HackingGameNet.WordGuessMessage|HackingGameNet::WordGuessMessage]] : Envoie le mot choisi (Joueur → serveur)
- [[HackingGameNet.BonusGuessMessage|HackingGameNet::BonusGuessMessage]] : Envoie le bonus choisi (Joueur → serveur)
- [[HackingGameNet.CorrectWordResultMessage|HackingGameNet::CorrectWordResultMessage]] : Prévient que le mot est bon (Serveur → joueur)
- [[HackingGameNet.WrongWordResultMessage|HackingGameNet::WrongWordResultMessage]] : Prévient que le mot est faux et donne l'indice (Serveur → joueur)
- [[HackingGameNet.RemoveDudResultMessage|HackingGameNet::RemoveDudResultMessage]] : Retire un mauvais mot (Serveur → joueur)
- [[HackingGameNet.ResetGuessesResultMessage|HackingGameNet::ResetGuessesResultMessage]] : Remet tous les essais (Serveur → joueur)
- [[PlayerStartPickingLockMsg]] : Prévient que le joueur commence à crocheter une serrure (Joueur → serveur)
- [[PlayerPickedLockMsg]] : Prévient que la serrure est crochetée (Joueur → serveur)
- [[BreakLockpickMsg]] : Prévient qu'une épingle est cassée (Joueur → serveur)
- [[PlayerUnlockedWithKeyMsg]] : Prévient qu'une serrure a été ouverte avec une clé (Serveur → joueur)
- [[LockpickingCrimeCheckedMsg]] : Dit si le crochetage est un délit (Serveur → joueur)
- [[PlayerEnteredKeycodeMsg]] : Envoie le code tapé sur un clavier (Joueur → serveur)
- [[KeycodeEvaluatedMsg]] : Dit si le code est bon (Serveur → joueur)
