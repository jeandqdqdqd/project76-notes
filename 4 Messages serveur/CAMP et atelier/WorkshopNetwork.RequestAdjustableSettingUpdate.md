---
type: "message"
role: "Demande à changer un réglage d'un objet construit"
categorie: "CAMP et atelier"
sens: "Joueur → serveur"
numero: 426
aliases: ["WorkshopNetwork::RequestAdjustableSettingUpdate"]
---
# WorkshopNetwork::RequestAdjustableSettingUpdate

Système : [[CAMP et atelier]] · Catégorie : [[Messages serveur - CAMP et atelier]]

Demande à changer un réglage d'un objet construit.

- Sens : **Joueur → serveur**
- Numéro : 426
- Envoyé par : [[sub_140A7DDD0]]<br>[[sub_140A7E1E0]]<br>[[sub_140A7E7F0]]<br>[[sub_140A7EF90]]<br>… (5 en tout)
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145E463E8`
- Lit et écrit ses données : `sub_1427C1620`
- Cheat Engine : `Project76Profile.exe+A7DDD0`

## Données transportées

- `WorkshopObjectID`
- `PlayerAdjustableSettingsType`
- `settingID`
- `TargetType`
- `auiValue`
- `TimeMeasurementType`
- `abValue`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
