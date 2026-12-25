---
type: "message"
role: "Dessine les points d'apparition des PNJ, pour les tests"
categorie: "Tests et développement"
sens: "Serveur → joueur"
numero: 257
---
# DrawNPCSpawningDebugGeoMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Tests et développement]]

Dessine les points d'apparition des PNJ, pour les tests.

- Sens : **Serveur → joueur**
- Numéro : 257
- Envoyé par : Absente : c'est le serveur qui l'envoie
- Envoi appelé par : non trouvé
- Reçu par : `sub_142797C80`
- Vtable IDA : `0x14640C538`
- Lit et écrit ses données : `sub_14276FE40`
- Cheat Engine : `Project76Profile.exe+2797C80`

## Données transportées

- `Coordinates.x`
- `Coordinates.y`
- `Coordinates.z`
- `TimeToDisplay`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
