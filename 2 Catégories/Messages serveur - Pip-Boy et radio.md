---
type: "catégorie"
elements: 15
---
# Messages serveur - Pip-Boy et radio

Système : [[Interface et Pip-Boy]]

15 éléments.

- [[EnablePlayerPipboyRequest]] : Demande à activer ou couper le Pip-Boy (Joueur → serveur)
- [[UpdatePipboyStatus]] : Allume ou éteint le Pip-Boy ou sa radio (supposé) (Serveur → joueur)
- [[UpdatePipboyActivityMsg]] : Prévient de ce que le joueur fait dans le Pip-Boy (Joueur → serveur)
- [[RequestShowPipboyLightFromServerMsg]] : Demande à allumer ou éteindre la lampe du Pip-Boy (Joueur → serveur)
- [[TunePipboyReceiverRequest]] : Demande à changer de station de radio (Joueur → serveur)
- [[ServerSetPipboyTuningMessage]] : Change la station de radio du Pip-Boy (Serveur → joueur)
- [[AddRadioStationMessage]] : Ajoute des stations de radio (Serveur → joueur)
- [[TransmitterDetectionMessage]] : Prévient qu'une station est captée ou perdue (Serveur → joueur)
- [[RadioSignalTrackerStartMessage]] : Commence à suivre un signal radio (Serveur → joueur)
- [[RadioSignalTrackerStopMessage]] : Arrête de suivre un signal radio (Serveur → joueur)
- [[SetReceiversActive]] : Active ou coupe un récepteur radio (Serveur → joueur)
- [[UpdateClientPipboyStatic]] : Règle les parasites de la radio du Pip-Boy (Serveur → joueur)
- [[KillClientPipboySounds]] : Coupe les sons du Pip-Boy (Serveur → joueur)
- [[PlayQuestRadioFile]] : Joue un fichier de radio de quête (Serveur → joueur)
- [[PlayQuestRadioSound]] : Joue un son de radio de quête (Serveur → joueur)
