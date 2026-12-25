---
type: "message"
role: "Prévient qu'une station est captée ou perdue"
categorie: "Pip-Boy et radio"
sens: "Serveur → joueur"
numero: 127
---
# TransmitterDetectionMessage

Système : [[Interface et Pip-Boy]] · Catégorie : [[Messages serveur - Pip-Boy et radio]]

Prévient qu'une station est captée ou perdue.

- Sens : **Serveur → joueur**
- Numéro : 127
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : [[sub_1427B6C70]]
- Vtable IDA : `0x14640EAF8`
- Lit et écrit ses données : `sub_142778EE0`
- Cheat Engine : `Project76Profile.exe+27B6C70`

## Données transportées

- `StationDetected`
- `StationSourceFormID`
- `StationNameID`
- `StationFreq`
- `StationFullRemove`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
