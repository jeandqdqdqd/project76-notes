---
type: "accueil"
---
# Fallout 76 (Project 76) : structure du jeu

Tout concerne `Project76Profile.exe`. Les adresses ne valent que pour cet exe.

**Un mot inconnu ?** Structure, Papyrus, vtable… : tout est expliqué dans le [[Lexique]].

## Comment ça marche ?

Une fiche par sujet : tout le calcul, du début à la fin, avec un exemple chiffré.

- **[[Comment marche la discrétion]]** : Pourquoi un PNJ te voit, t'entend, ou passe à côté de toi.
- **[[Comment marche le VATS]]** : D'où vient le pourcentage affiché, et comment se charge un critique.
- **[[Comment marchent les dégâts]]** : Le trajet d'un coup, de l'arme jusqu'à la barre de vie.
- **[[Comment marche la persuasion]]** : La chance de réussir un choix de dialogue avec le Charisme.
- **[[Comment marche le crochetage]]** : La bonne zone, la zone où la serrure tourne un peu, et la casse de l'épingle.
- **[[Comment marche le CAMP]]** : Le prix du déplacement, la zone, le budget et les fils électriques.

## Chercher dans un tableau

Le tableau des réglages contient ceux du VATS et ceux qu’un calcul utilise. Les autres sont dans [[Réglages - Combat|les listes par catégorie]].

Trie en cliquant sur une colonne, et change de catégorie avec le menu en haut à gauche du tableau.

- [[0 Tableaux/Tableau - Réglages.base|Réglages]]
- [[0 Tableaux/Tableau - Formules.base|Formules]]
- [[0 Tableaux/Tableau - Messages serveur.base|Messages serveur]]
- [[0 Tableaux/Tableau - Classes.base|Classes]]
- [[0 Tableaux/Tableau - Fonctions IDA.base|Fonctions IDA]]
- [[0 Tableaux/Tableau - Fonctions Papyrus.base|Fonctions Papyrus]]

## La carte

![[Carte du jeu.canvas]]

## Les systèmes du jeu

- [[VATS]] : Le système de visée assistée : ouverture, cible, chance de toucher et coups critiques.
- [[Combat et armes]] : Les armes, les munitions, les projectiles, les dégâts et les armures.
- [[Joueur]] : Le personnage du joueur : statistiques, commandes, survie et apparence.
- [[PNJ et IA]] : Les personnages, les créatures, leurs réactions et leurs factions.
- [[Discrétion]] : Être vu ou entendu, et rester caché.
- [[Déplacements et téléportation]] : Marcher, voyager, se téléporter et passer les portes.
- [[Inventaire et objets]] : Ramasser, ranger, fabriquer et déplacer des objets.
- [[Commerce et boutique]] : Les échanges, les distributeurs, les vendeurs et la boutique Atomic.
- [[CAMP et atelier]] : Construire, réparer, câbler et gérer son CAMP.
- [[Perks, magie et effets]] : Les perks, les effets, la chimie et les mutations.
- [[Quêtes et dialogues]] : Les quêtes, leurs étapes, les scènes et les dialogues.
- [[Événements et modes de jeu]] : Les événements publics, les expéditions, les silos et Nuclear Winter.
- [[Monde et lieux]] : Les cellules, les régions, la météo et le temps.
- [[Terminaux, portes et activation]] : Activer un objet, ouvrir une porte, crocheter et pirater.
- [[Interface et Pip-Boy]] : Les menus, le Pip-Boy, les messages et les textes.
- [[Caméra et graphismes]] : La caméra, les images, la lumière et les effets visuels.
- [[Son et voix]] : Les sons, la musique, la radio et les voix.
- [[Animation et physique]] : Les animations et les collisions (moteur Havok).
- [[Réseau et serveur]] : Ce que le jeu envoie au serveur et reçoit de lui. Le code du serveur n’est pas dans l’exe.
- [[Fiches du jeu]] : Les données du jeu (fichiers .esm) et les classes qui les contiennent.
- [[Scripts et moteur]] : Les bases techniques : scripts Papyrus, moteur, tests et sauvegarde.
- [[Démarrage du jeu]] : du lancement au monde.

## Comment s'en servir

- **Ctrl+O** : ouvrir une note par son nom, par exemple `TESObjectWEAP` ou `RequestPickUpItemMsg`.
- **Ctrl+Maj+F** : chercher un mot partout, par exemple `lunchbox`.
- **Ctrl+G** : la vue graphique. Elle montre d'abord les systèmes et les catégories. Efface le filtre pour tout voir : c'est lent.
- **Vue graphique locale**, dans le menu d'une note : montre seulement ce qui lui est lié. C'est la plus utile.
- **Liens entrants** : ce qui utilise la note ouverte.

## Les dossiers

| Dossier | Contenu | Notes |
|---|---|---|
| 0 Comment ça marche | Les grands calculs expliqués, avec des exemples | 6 |
| 0 Tableaux | Les tableaux à trier et à filtrer | 6 |
| Mes notes | Tes propres découvertes | |
| IA | Un index pour chercher vite, lisible par une IA | |
| 1 Systèmes | Les grandes parties du jeu | 22 |
| 2 Catégories | Les listes par thème | 153 |
| 3 Classes | Les classes du jeu, leurs parents et leurs structures | 4439 |
| 4 Messages serveur | Ce que le jeu échange avec le serveur | 432 |
| 5 Formules | Les calculs du jeu | 113 |
| 6 Fonctions Papyrus | Les actions que les scripts peuvent demander au moteur | 1079 |
| 7 Scripts | Les scripts du jeu | 5978 |
| 8 Réglages | Les réglages lus par un calcul, ceux du VATS, et les listes des 10 000 réglages | 2222 |
| 9 Fonctions IDA | Les fonctions reliées aux réglages, formules et messages, avec leur calcul brut | 1985 |
| 10 Quêtes et objets | Les quêtes et objets gérés par au moins 3 scripts | 311 |

## Le faire lire par une IA

Donne-lui ce dossier et demande-lui de lire d’abord `AGENTS.md`.

## Tes notes

Écris dans **Mes notes**. Commence par [[Comment noter une découverte]].

## Ce qui est sûr ou non

- **Lu dans l'exe** : les noms, les adresses et les parents des classes.
- **Souvent supposé** : « à quoi ça sert », déduit du nom. Chaque note indique sa certitude quand elle est connue.
- **Absent** : le code du serveur, et les fonctions de l'exe qui n'ont pas de nom.
