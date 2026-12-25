---
type: "système"
---
# Démarrage du jeu

Les étapes entre le lancement et l’arrivée dans le monde. Les noms qui commencent par `map_` sont inventés : dans IDA, cherche l’adresse.


## 1. Lancement du programme

- Préparation : [[sub_142863E70]] (`map_demarrage_principal`)
- Interface et client de connexion : [[sub_1443F8060]] (`map_bps_client_startup`)

## 2. Services Bethesda

- Démarrage du BDK : [[sub_1441F57C0]] (`map_bdk_creating`)
- Démarrage du BDK : [[sub_1441F7810]] (`map_bdk_starting`)
- Fin de l'attente : [[sub_144149D50]] (`map_bdk_initialized`)

## 3. Données du jeu

- Fil de chargement : [[sub_142886120]] (`InitGameDataThread_run`)
- Fil de chargement : [[sub_142882F90]] (`InitGameData`)
- Archives .ba2 : [[sub_1428850E0]] (`map_register_resource_archives`)
- La boucle du jeu démarre : [[sub_1428669E0]] (`map_boucle_principale`)
- La boucle du jeu démarre : [[sub_142869C50]] (`Main_OnIdle`)
- SeventySix.esm : [[sub_142868790]] (`InitTES`)
- SeventySix.esm : [[sub_140CCD920]] (`TESDataHandler_CompileFiles`)
- SeventySix.esm : [[sub_140CD5B60]] (`map_multithreaded_init`)
- Derniers systèmes : [[sub_142884040]] (`PostInitTES`)

## 4. Demande du monde

- La commande : [[sub_1413C2B20]] (`map_commande_CCOW`)
- Attente des données : [[sub_142874300]] (`map_gamedata_wait`)
- Cellule de départ et téléportation : [[sub_142A2DD60]] (`map_ccow_vers_monde`)
- Cellule de départ et téléportation : [[sub_1412F4AB0]] (`TESWorldSpace_LoadCell`)
- Cellule de départ et téléportation : [[sub_142A2DED0]] (`map_demande_teleportation`)

## 5. Chargement du monde

- Placement du joueur : [[sub_142A4D240]] (`map_deplacer_joueur`)
- Placement du joueur : [[sub_142A4C610]] (`PositionPlayer`)
- Placement du joueur : [[sub_140CA3610]] (`TES_SetWorldSpace`)
- Placement du joueur : [[sub_140CA3FB0]] (`TES_LeaveInterior`)
- Écran de chargement : [[sub_142229A40]] (`map_setting_hudmode`)
- Cellules autour du joueur : [[sub_142872D80]] (`Main_CellUpdates`)
- Cellules autour du joueur : [[sub_140DFA4E0]] (`LoadedAreaManager_LoadExteriorCell`)
- Cellules autour du joueur : [[sub_140CA4DF0]] (`TES_LoadExteriorCell`)
- Cellules autour du joueur : [[sub_1411907F0]] (`ExteriorCellLoader_AttachLoadedCell`)
- Vérification finale : [[sub_142A43F50]] (`HandlePositionPlayerEntityRequest`)
- Tu es dans le monde : [[sub_140CA8B30]] (`TES_HideLoadingMenu`)

