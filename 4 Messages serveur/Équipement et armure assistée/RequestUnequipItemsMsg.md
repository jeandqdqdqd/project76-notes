---
type: "message"
role: "Demande à retirer un ou plusieurs objets équipés"
categorie: "Équipement et armure assistée"
sens: "Joueur → serveur"
numero: 69
---
# RequestUnequipItemsMsg

Système : [[Combat et armes]] · Catégorie : [[Messages serveur - Équipement et armure assistée]]

Demande à retirer un ou plusieurs objets équipés.

- Sens : **Joueur → serveur**
- Numéro : 69
- Envoyé par : [[sub_140D8F560]]<br>[[sub_142788BE0]]
- Envoi appelé par : `sub_140D8E530`<br>[[sub_142A2F000]]<br>`sub_142A54B90`
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x145ED0598`
- Lit et écrit ses données : `sub_140D908A0`
- Cheat Engine : `Project76Profile.exe+D8F560`

## Données transportées

- `ItemList`
- `Equip`

## Famille

- Parent : [[BaseRequestEquipUnequipItemsMsg]]
- Tous les parents : [[BaseRequestEquipUnequipItemsMsg]], [[BaseGameNetworkMessage]]
