---
type: "message"
role: "Donne les infos de départ : personnage, heure, lieu et position"
categorie: "Connexion, temps et synchro"
sens: "Serveur → joueur"
numero: 289
---
# InitialClientInfoMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Connexion, temps et synchro]]

Donne les infos de départ : personnage, heure, lieu et position.

- Sens : **Serveur → joueur**
- Numéro : 289
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : [[sub_142787E50]]
- Vtable IDA : `0x146403748`
- Lit et écrit ses données : `sub_142787720`
- Cheat Engine : `Project76Profile.exe+2787E50`

## Données transportées

- `m_playerCharacterId`
- `m_serverHour`
- `m_serverTime`
- `m_locationId`
- `m_position.x`
- `m_position.y`
- `m_position.z`
- `m_heading`
- `m_newCharacter`
- `m_inCharGen`
- `m_visitorType`
- `m_quickplayKeyword`
- `m_worldType`
- `m_peerNumber`
- `m_sVivoxKeyIssuer`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
