---
type: "catégorie"
elements: 23
---
# Messages serveur - Combat et VATS

Système : [[Combat et armes]]

23 éléments.

- [[RequestVATSOpen]] : Demande à ouvrir le VATS (Joueur → serveur)
- [[RequestCriticalVATSMsg]] : Demande à utiliser un coup critique en VATS (Joueur → serveur)
- [[EnableClientToSpendVATSCrit]] : Autorise le joueur à dépenser son coup critique (Serveur → joueur)
- [[RequestHitEvent]] : Signale une touche (Joueur → serveur)
- [[RequestHitsOnActors]] : Signale des touches sur des personnages (Joueur → serveur)
- [[PerformHitsOnActors]] : Applique des touches sur des personnages (Serveur → joueur)
- [[RequestFriendlyHit]] : Signale une touche sur un allié (Joueur → serveur)
- [[RequestDamageDestructibleObject]] : Signale des dégâts sur un objet destructible (Joueur → serveur)
- [[RequestHavokImpulses]] : Demande à pousser des objets avec la physique (Joueur → serveur)
- [[CreateProjectileMessageClient]] : Prévient que le joueur a tiré un projectile (Joueur → serveur)
- [[CreateProjectileMessageServer]] : Fait apparaître un projectile chez le joueur (Serveur → joueur)
- [[CreateChainExplosionMessageServer]] : Déclenche une explosion en chaîne (Serveur → joueur)
- [[PlayerActivatedExplosionTimerMsg]] : Prévient que le joueur a déclenché un explosif à retardement (Joueur → serveur)
- [[ShowHitFeedbackMsg]] : Affiche l'effet d'une touche réussie (Serveur → joueur)
- [[HUDShowHitIndicatorMsg]] : Affiche les dégâts faits à une cible (Serveur → joueur)
- [[PredictKillDeniedMsg]] : Annule une mort que le jeu avait affichée trop tôt (Serveur → joueur)
- [[RequestReconMarkMessage]] : Demande à marquer une cible repérée avec une lunette (Joueur → serveur)
- [[DoPerkFanFareMessage]] : Joue l'effet spécial d'un perk (Serveur → joueur)
- [[MysteriousStrangerMsg]] : Fait apparaître le Mystérieux étranger (Serveur → joueur)
- [[MysteriousSaviorMsg]] : Fait apparaître le Mystérieux sauveur (Serveur → joueur)
- [[AddInstantEffectMessage]] : Applique tout de suite un effet, comme un soin (Serveur → joueur)
- [[NotifyPlayerAddictionMsg]] : Prévient que le joueur est devenu dépendant (Serveur → joueur)
- [[CameraWeaponFireMsg]] : Prévient qu'une photo a été prise, avec les cibles visibles (Joueur → serveur)
