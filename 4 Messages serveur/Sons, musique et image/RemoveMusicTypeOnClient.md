---
type: "message"
role: "Retire une musique"
categorie: "Sons, musique et image"
sens: "Serveur → joueur"
numero: 65
---
# RemoveMusicTypeOnClient

Système : [[Son et voix]] · Catégorie : [[Messages serveur - Sons, musique et image]]

Retire une musique.

- Sens : **Serveur → joueur**
- Numéro : 65
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_14278FBD0`
- Vtable IDA : `0x146409E88`
- Lit et écrit ses données : `sub_14278FB20`
- Cheat Engine : `Project76Profile.exe+278FBD0`

## Données transportées

- `BSMusicEvent::MUSIC_MESSAGE_TYPE`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
