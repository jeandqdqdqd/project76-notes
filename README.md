# Project 76 : structure du jeu (coffre Obsidian)

Notes de rétro-ingénierie en français sur **un seul exécutable** : une version de développement de Fallout 76. Classes, réglages, formules, messages serveur et scripts y sont reliés entre eux.

## L'exe étudié

| | |
|---|---|
| Nom du fichier | `Project76Profile.exe` |
| Version | **0.1.1065.0** |
| Nom du produit | Project 76 (nom d'origine : `Project76.exe`) |
| Date de compilation | 10 mai 2022, 03:57:59 UTC |
| Taille du fichier | 145 264 128 octets |
| Taille en mémoire | 171 929 600 octets |
| Adresse de base | `0x140000000` |
| SHA-256 | `6953979d12e6f6ad5fb949c62180657fc66642f7b90dfe77d08a631597b17bf0` |

**Source :** cet exe est identique, octet pour octet, à celui de [ce message sur UnknownCheats](https://www.unknowncheats.me/forum/4066522-post1.html).

**Les adresses ne valent que pour ce fichier.** Pour vérifier le tien dans PowerShell :

```powershell
Get-FileHash .\Project76Profile.exe -Algorithm SHA256
```

Si le résultat est différent, les noms peuvent encore servir, mais les adresses et les décalages seront sans doute faux.

## À quoi ça sert ?

À comprendre comment le jeu est construit, sans partir de zéro dans IDA. Par exemple : trouver où sont rangés les dégâts d'une arme, comment se calcule la chance de toucher, ou quel script gère une quête.

**En trois mots :**

- **Classe** : un type d'objet du jeu, comme une arme ou un personnage.
- **Structure** : le plan d'un objet en mémoire, qui dit où est rangée chaque donnée.
- **Papyrus** : le langage de script des jeux Bethesda, qui gère les quêtes, les objets et les événements.

Les autres mots (vtable, décalage, réglage…) sont expliqués dans la note [Lexique](Lexique.md) du coffre.

## Ouvrir le coffre

1. Télécharge ce dépôt : **Code**, puis **Download ZIP**, et décompresse-le.
2. Dans [Obsidian](https://obsidian.md), choisis **Ouvrir un dossier comme coffre**.
3. Commence par la note **Accueil**.

Il y a plus de 16 000 notes : la première ouverture peut être longue.

## Contenu

| Dossier | Contenu | Notes |
|---|---|---|
| `0 Comment ça marche` | Discrétion, VATS, dégâts, persuasion, crochetage, C.A.M.P. : le calcul complet et un exemple | 6 |
| `0 Tableaux` | Tableaux à trier et à filtrer | 6 |
| `1 Systèmes` | Les grandes parties du jeu | 22 |
| `2 Catégories` | Les listes par thème | 153 |
| `3 Classes` | Classes, parents et structures | 4 439 |
| `4 Messages serveur` | Échanges entre le jeu et le serveur | 432 |
| `5 Formules` | Calculs du jeu | 113 |
| `6 Fonctions Papyrus` | Fonctions du moteur appelables par les scripts | 1 079 |
| `7 Scripts` | Rôle des scripts du jeu | 5 978 |
| `8 Réglages` | Réglages du jeu | 2 222 |
| `9 Fonctions IDA` | Fonctions liées aux réglages, formules et messages | 1 985 |
| `10 Quêtes et objets` | Quêtes et objets gérés par au moins 3 scripts | 311 |
| `IA` | Index à lire par une IA (voir `AGENTS.md`) | |

## Lire une adresse

| Outil | Forme |
|---|---|
| IDA | `0x148013010` |
| Cheat Engine | `Project76Profile.exe+8013010` |

Pour passer de l'une à l'autre, enlève ou ajoute `0x140000000`.

## Fiabilité

- **Lu dans l'exe** : les noms, les adresses et les parents des classes.
- **Souvent supposé** : le rôle de chaque élément, déduit de son nom. Les notes indiquent leur certitude quand elle est connue.
- **Absent** : le code du serveur.

## Avertissement

Projet non officiel, sans lien avec Bethesda Softworks ni ZeniMax Media. Fallout et les noms cités appartiennent à leurs propriétaires. Ce dépôt ne contient ni l'exe, ni les fichiers du jeu, ni les scripts `.psc`.
