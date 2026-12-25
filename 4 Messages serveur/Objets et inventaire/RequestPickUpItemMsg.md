---
type: "message"
role: "Demande à ramasser un objet"
categorie: "Objets et inventaire"
sens: "Joueur → serveur"
numero: 58
---
# RequestPickUpItemMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Demande à ramasser un objet.

- Sens : **Joueur → serveur**
- Numéro : 58
- Envoyé par : [[sub_142788EB0]]<br>[[sub_142797FC0]]
- Envoi appelé par : `sub_141405C40`<br>`sub_142A49A00`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146403B18`
- Lit et écrit ses données : `sub_142775EE0`
- Cheat Engine : `Project76Profile.exe+2788EB0`
- Nom trouvé dans le code : `Main::RequestPickUpObjectOnServer`

## Données transportées

- `ItemId`
- `FormId`
- `EntityId`
- `Count`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
