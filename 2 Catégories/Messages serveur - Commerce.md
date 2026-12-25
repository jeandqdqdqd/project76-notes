---
type: "catégorie"
elements: 37
---
# Messages serveur - Commerce

Système : [[Commerce et boutique]]

37 éléments.

- [[SecureTrading.RequestPlayerTradeBegin|SecureTrading::RequestPlayerTradeBegin]] : Demande à commencer un échange avec un joueur (Joueur → serveur)
- [[SecureTrading.PlayerTradeBegin|SecureTrading::PlayerTradeBegin]] : Prévient que l'échange commence (Serveur → joueur)
- [[SecureTrading.PlayerTradeInviteTimeout|SecureTrading::PlayerTradeInviteTimeout]] : Prévient que l'invitation à échanger a expiré (Serveur → joueur)
- [[SecureTrading.RequestPlayerTradeEnd|SecureTrading::RequestPlayerTradeEnd]] : Demande à finir l'échange (Joueur → serveur)
- [[SecureTrading.PlayerTradeEnd|SecureTrading::PlayerTradeEnd]] : Prévient que l'échange est fini (Serveur → joueur)
- [[SecureTrading.RequestPlayerTradeCreateOffer|SecureTrading::RequestPlayerTradeCreateOffer]] : Demande à proposer un objet, avec son prix (Joueur → serveur)
- [[SecureTrading.PlayerTradeCreateOffer|SecureTrading::PlayerTradeCreateOffer]] : Affiche une nouvelle offre (Serveur → joueur)
- [[SecureTrading.RequestPlayerTradeDeleteOffer|SecureTrading::RequestPlayerTradeDeleteOffer]] : Demande à retirer une offre (Joueur → serveur)
- [[SecureTrading.PlayerTradeDeleteOffer|SecureTrading::PlayerTradeDeleteOffer]] : Retire une offre (Serveur → joueur)
- [[SecureTrading.RequestPlayerTradeAcceptOffer|SecureTrading::RequestPlayerTradeAcceptOffer]] : Demande à accepter une offre (Joueur → serveur)
- [[SecureTrading.PlayerTradeAcceptOffer|SecureTrading::PlayerTradeAcceptOffer]] : Confirme qu'une offre est acceptée (Serveur → joueur)
- [[SecureTrading.PlayerTradeAcceptFail|SecureTrading::PlayerTradeAcceptFail]] : Prévient que l'achat a échoué (Serveur → joueur)
- [[SecureTrading.RequestPlayerTradeRejectOffer|SecureTrading::RequestPlayerTradeRejectOffer]] : Demande à refuser une offre (Joueur → serveur)
- [[SecureTrading.PlayerTradeRejectOffer|SecureTrading::PlayerTradeRejectOffer]] : Prévient qu'une offre est refusée (Serveur → joueur)
- [[SecureTrading.RequestPlayerTradeRequestItem|SecureTrading::RequestPlayerTradeRequestItem]] : Demande un objet à l'autre joueur (Joueur → serveur)
- [[SecureTrading.PlayerTradeRequestItem|SecureTrading::PlayerTradeRequestItem]] : Prévient que l'autre joueur demande un objet (Serveur → joueur)
- [[SecureTrading.RequestPlayerTradeCancelRequestItem|SecureTrading::RequestPlayerTradeCancelRequestItem]] : Annule la demande d'un objet (Joueur → serveur)
- [[SecureTrading.PlayerTradeCancelRequestItem|SecureTrading::PlayerTradeCancelRequestItem]] : Prévient que la demande d'un objet est annulée (Serveur → joueur)
- [[SecureTrading.RequestPlayerTradeSyncOffers|SecureTrading::RequestPlayerTradeSyncOffers]] : Envoie la liste de ses offres (Joueur → serveur)
- [[SecureTrading.PlayerTradeSyncOffers|SecureTrading::PlayerTradeSyncOffers]] : Donne la liste des offres à jour (Serveur → joueur)
- [[SecureTradingCampVending.RequestCampVendingMachineInventory|SecureTradingCampVending::RequestCampVendingMachineInventory]] : Demande le contenu d'un distributeur de CAMP (Joueur → serveur)
- [[SecureTradingCampVending.RequestPlayerVendingBegin|SecureTradingCampVending::RequestPlayerVendingBegin]] : Demande à ouvrir un distributeur de joueur (Joueur → serveur)
- [[SecureTradingCampVending.PlayerVendingBegin|SecureTradingCampVending::PlayerVendingBegin]] : Prévient que le distributeur est ouvert, avec le nom du vendeur (Serveur → joueur)
- [[SecureTradingCampVending.RequestPlayerVendingEnd|SecureTradingCampVending::RequestPlayerVendingEnd]] : Demande à fermer le distributeur (Joueur → serveur)
- [[SecureTradingCampVending.RequestPlayerVendingCreateOffer|SecureTradingCampVending::RequestPlayerVendingCreateOffer]] : Demande à mettre un objet en vente (Joueur → serveur)
- [[SecureTradingCampVending.PlayerVendingCreateOffer|SecureTradingCampVending::PlayerVendingCreateOffer]] : Affiche un objet mis en vente (Serveur → joueur)
- [[SecureTradingCampVending.PlayerVendingRemoveOffer|SecureTradingCampVending::PlayerVendingRemoveOffer]] : Retire un objet de la vente (Serveur → joueur)
- [[SecureTradingCampVending.RequestPlayerVendingAcceptOffer|SecureTradingCampVending::RequestPlayerVendingAcceptOffer]] : Demande à acheter un objet du distributeur (Joueur → serveur)
- [[SecureTradingCampVending.PlayerVendingAcceptOffer|SecureTradingCampVending::PlayerVendingAcceptOffer]] : Confirme l'achat au distributeur (Serveur → joueur)
- [[SecureTradingCampVending.PlayerVendingAcceptFail|SecureTradingCampVending::PlayerVendingAcceptFail]] : Prévient que l'achat au distributeur a échoué (Serveur → joueur)
- [[SecureTradingCampVending.ShowCampDispenserResultMsg|SecureTradingCampVending::ShowCampDispenserResultMsg]] : Affiche l'objet donné par un distributeur de CAMP (Serveur → joueur)
- [[SecureTradingCampVending.ShowItemSoldHudMessage|SecureTradingCampVending::ShowItemSoldHudMessage]] : Affiche qu'un objet du joueur a été vendu (Serveur → joueur)
- [[SecureTradingCampVending.ShowVendingDisabledMsg|SecureTradingCampVending::ShowVendingDisabledMsg]] : Prévient que les distributeurs sont désactivés (Serveur → joueur)
- [[VendorBusyClientMsg]] : Prévient que le vendeur est occupé (Serveur → joueur)
- [[ResetVendorMsg]] : Demande à remettre à zéro un vendeur (Joueur → serveur)
- [[PlayerCurrencyUpdateNotificationMsg]] : Affiche un gain ou une perte de monnaie (Serveur → joueur)
- [[AtomUpdateNotificationMsg]] : Affiche le nouveau nombre d'Atomes (Serveur → joueur)
