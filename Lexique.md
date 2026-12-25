---
type: "lexique"
---
# Lexique

Les mots qui reviennent partout dans ce coffre. Retour : [[Accueil]].

| Mot | C'est quoi | À quoi ça sert | Exemple |
|---|---|---|---|
| **Classe** | Un type d'objet du jeu : arme, personnage, menu… | Savoir à quoi on a affaire, et de quels parents il hérite | [[TESObjectWEAP]] : une arme |
| **Structure** | Le plan d'un objet en mémoire : quelle donnée est rangée à quel endroit | Lire ou modifier la bonne donnée | Dans [[TESObjectWEAP]], les dégâts de base sont à `+0x392` |
| **Décalage** (`+0x…`) | La distance entre le début de l'objet et une donnée | Adresse de l'objet + décalage = adresse de la donnée | `+0x70` : position X d'un objet placé |
| **Vtable** | La liste des fonctions d'une classe | Trouver ce que la classe sait faire | |
| **Réglage** | Une valeur nommée que le jeu lit | Voir ou changer un comportement du jeu | [[fVATSMaxChance]] |
| **Formule** | Un calcul du jeu, réécrit simplement | Comprendre d'où vient un résultat | Portée = allonge × [[fCombatDistance]] × taille |
| **Papyrus** | Le langage de script des jeux Bethesda | Gérer les quêtes, objets, terminaux et événements | |
| **Script** | Un petit programme écrit en Papyrus | Savoir ce qui gère une quête ou un objet | [[WorkshopScript (script)]] |
| **Fonction Papyrus** | Une action du moteur qu'un script peut demander | Trouver le code de cette action dans l'exe | [[objectreference.MoveTo]] : déplacer un objet |
| **Message serveur** | Une information échangée entre le jeu et le serveur | Savoir ce qui dépend du serveur | [[RequestPickUpItemMsg]] : ramasser un objet |
| **Havok** | Le moteur de physique et d'animation utilisé par le jeu | Comprendre une collision, un saut, un ragdoll ou une animation | [[Classes - Physique et animation Havok]] |
| **Ragdoll** | Un corps qui tombe selon la physique, sans animation | Comprendre la chute d'un personnage mort | |
| **Scaleform** | L'outil qui affiche les menus du jeu | Comprendre comment un menu s'affiche | [[Classes - Bibliothèques externes]] |
| **`sub_…`** | Une fonction sans nom connu : IDA utilise son adresse | La retrouver dans IDA avec la touche **G** | [[sub_1424237D0]] |

**Les outils :** [Obsidian](https://obsidian.md) affiche les notes et leurs liens. **IDA** montre le code de l'exe. **Cheat Engine** montre la mémoire du jeu pendant qu'il tourne.
