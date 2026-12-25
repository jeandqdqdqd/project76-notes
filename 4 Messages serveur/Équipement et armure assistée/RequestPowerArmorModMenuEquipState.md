---
type: "message"
role: "Demande à équiper ou retirer une pièce dans le menu de l'armure assistée"
categorie: "Équipement et armure assistée"
sens: "Joueur → serveur"
numero: 391
---
# RequestPowerArmorModMenuEquipState

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Équipement et armure assistée]]

Demande à équiper ou retirer une pièce dans le menu de l'armure assistée.

- Sens : **Joueur → serveur**
- Numéro : 391
- Envoyé par : [[sub_14278D980]]
- Envoi appelé par : [[sub_1423E3DA0]]<br>`sub_1423E3EB0`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x1464078D8`
- Lit et écrit ses données : `sub_142776300`
- Cheat Engine : `Project76Profile.exe+278D980`
- Nom trouvé dans le code : `MainNetwork::RequestPowerArmorModMenuEquipState`

## Données transportées

- `m_itemId`
- `m_equip`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
