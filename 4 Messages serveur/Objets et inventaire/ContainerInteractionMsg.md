---
type: "message"
role: "Gère l'ouverture d'un conteneur ou d'un vendeur"
categorie: "Objets et inventaire"
sens: "Les deux sens"
numero: 66
---
# ContainerInteractionMsg

Système : [[Inventaire et objets]] · Catégorie : [[Messages serveur - Objets et inventaire]]

Gère l'ouverture d'un conteneur ou d'un vendeur.

- Sens : **Les deux sens**
- Numéro : 66
- Envoyé par : [[sub_14238B230]]<br>[[sub_14238B900]]<br>[[sub_14238BB90]]<br>[[sub_14238D170]]<br>… (5 en tout)
- Envoi appelé par : `sub_1423903F0`<br>`sub_1426DB0E0`
- Reçu par : `sub_1427AAB60`
- Vtable IDA : `0x14633FED0`
- Lit et écrit ses données : `sub_1423908C0`
- Cheat Engine : `Project76Profile.exe+238B230`

## Données transportées

- `INTERACT_TYPE`
- `VendorId`
- `ContainerRefId`
- `ItemServerId`
- `VendorFactionId`
- `ItemCount`
- `SellOnly`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
