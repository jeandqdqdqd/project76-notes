---
type: "message"
role: "Refuse la réapparition et donne la raison"
categorie: "Mort, réanimation et duels"
sens: "Serveur → joueur"
numero: 76
aliases: ["Transporting::DenyResurrectRequestMsg"]
---
# Transporting::DenyResurrectRequestMsg

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Mort, réanimation et duels]]

Refuse la réapparition et donne la raison.

- Sens : **Serveur → joueur**
- Numéro : 76
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : [[sub_1427E94B0]]
- Vtable IDA : `0x146410C68`
- Lit et écrit ses données : `sub_14276F960`
- Cheat Engine : `Project76Profile.exe+27E94B0`

## Données transportées

- `SpawnErrorType::Enum`
- `FastTravel::DenialReason`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
