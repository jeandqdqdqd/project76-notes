---
type: "message"
role: "Joue un son à une position"
categorie: "Sons, musique et image"
sens: "Serveur → joueur"
numero: 392
---
# PlaySoundAtLocationMsg

Système : [[Son et voix]] · Catégorie : [[Messages serveur - Sons, musique et image]]

Joue un son à une position.

- Sens : **Serveur → joueur**
- Numéro : 392
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_142792860`
- Vtable IDA : `0x14640AAB0`
- Lit et écrit ses données : `sub_142792670`
- Cheat Engine : `Project76Profile.exe+2792860`

## Données transportées

- `SoundPosition.x`
- `SoundPosition.y`
- `SoundPosition.z`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
