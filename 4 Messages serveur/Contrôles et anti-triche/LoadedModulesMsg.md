---
type: "message"
role: "Envoie la liste des DLL chargées dans le jeu"
categorie: "Contrôles et anti-triche"
sens: "Joueur → serveur"
numero: 198
---
# LoadedModulesMsg

Système : [[Réseau et serveur]] · Catégorie : [[Messages serveur - Contrôles et anti-triche]]

Envoie la liste des DLL chargées dans le jeu.

- Sens : **Joueur → serveur**
- Numéro : 198
- Envoyé par : [[sub_14253BF60]]
- Envoi appelé par : non trouvé
- Reçu par : Absente : c'est le serveur qui le traite
- Vtable IDA : `0x146385678`
- Lit et écrit ses données : `sub_142542BC0`
- Cheat Engine : `Project76Profile.exe+253BF60`
- Nom trouvé dans le code : `EnumLibrariesTask::Run::ModulesBlackList::Found`

## Données transportées

- `m_id`
- `m_modules`

## Famille

- Parent : [[BaseGameNetworkMessage]]
- Tous les parents : [[BaseGameNetworkMessage]]
