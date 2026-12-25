---
type: "catégorie"
elements: 8
---
# Messages serveur - Contrôles et anti-triche

Système : [[Réseau et serveur]]

8 éléments.

- [[ArchiveValidation.ChallengeRequestMsg|ArchiveValidation::ChallengeRequestMsg]] : Envoie la version du jeu et des informations sur ses fichiers (Joueur → serveur)
- [[ArchiveValidation.ChallengeMsg|ArchiveValidation::ChallengeMsg]] : Demande de vérifier des morceaux de fichiers (Serveur → joueur)
- [[ArchiveValidation.ChallengeResponseMsg|ArchiveValidation::ChallengeResponseMsg]] : Répond à la vérification des fichiers (Joueur → serveur)
- [[AuditClientSharedTitleStorageSettingsMessage]] : Envoie des réglages du joueur pour contrôle (Joueur → serveur)
- [[LoadedModulesMsg]] : Envoie la liste des DLL chargées dans le jeu (Joueur → serveur)
- [[PlayerCheatingEventToServer]] : Signale une triche détectée (Joueur → serveur)
- [[GameValidationInfractionNotify]] : Prévient d'infractions trouvées (Serveur → joueur)
- [[AcmReportMsg]] : Envoie un rapport de contrôle (supposé) (Joueur → serveur)
