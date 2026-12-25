---
type: "catégorie"
elements: 60
---
# Fonctions Papyrus - Fiches, listes et réglages

Système : [[Fiches du jeu]]

60 éléments.

- [[formlist.AddForm]] : Ajoute une fiche à la liste
- [[leveledactor.AddForm]] : Ajoute un personnage à la liste selon le niveau
- [[leveleditem.AddForm]] : Ajoute un objet à la liste selon le niveau
- [[leveledspell.AddForm]] : Ajoute un sort à la liste selon le niveau
- [[objectreference.AddKeyword]] : Ajoute un mot-clé à l'objet
- [[utility.CallGlobalFunction]] : Appelle une fonction globale par son nom et attend
- [[utility.CallGlobalFunctionNoWait]] : Appelle une fonction globale par son nom sans attendre
- [[formlist.Find]] : Donne la place d'une fiche dans la liste
- [[formlist.GetArray]] : Donne toute la liste
- [[formlist.GetAt]] : Donne la fiche à cette place
- [[objectreference.GetBaseObject]] : Donne la fiche de base de l'objet
- [[game.GetForm]] : Donne une fiche d'après son numéro
- [[game.GetFormByEditorID]] : Donne une fiche d'après son nom d'éditeur
- [[game.GetFormFromFile]] : Donne une fiche d'un fichier précis (.esm, .esp)
- [[form.GetFormID]] : Donne le numéro (FormID) de la fiche
- [[form.GetFormWeight]] : Donne le poids de l'objet
- [[game.GetGameSettingBool]] : Lit un réglage du jeu vrai ou faux (b...)
- [[game.GetGameSettingFloat]] : Lit un réglage du jeu à virgule (f...)
- [[game.GetGameSettingInt]] : Lit un réglage du jeu entier (i...)
- [[game.GetGameSettingString]] : Lit un réglage du jeu en texte (s...)
- [[game.GetGameSettingUInt]] : Lit un réglage du jeu entier positif (u...)
- [[form.GetGoldValue]] : Donne la valeur en argent
- [[form.GetReservingQuests]] : Donne les quêtes qui réservent cette fiche
- [[objectreference.GetSimpleNetworkState]] : Donne un petit état partagé en réseau
- [[formlist.GetSize]] : Donne le nombre de fiches
- [[globalvariable.GetValue]] : Lit une variable globale
- [[formlist.HasForm]] : Dit si la fiche est dans la liste
- [[form.HasKeyword]] : Dit si la fiche a ce mot-clé
- [[objectreference.HasKeyword]] : Dit s'il a ce mot-clé
- [[form.HasKeywordInFormList]] : Dit si la fiche a un mot-clé de la liste
- [[objectreference.HasKeywordInFormList]] : Dit s'il a un mot-clé de la liste
- [[objectreference.InstanceHasKeyword]] : Dit si cet exemplaire précis a ce mot-clé
- [[game.IsPluginInstalled]] : Dit si ce fichier de mod est chargé
- [[form.IsReserved]] : Dit si une quête réserve cette fiche
- [[objectreference.MarkQPClientDataInitializationComplete]] : Indique que les données d'une partie rapide sont prêtes
- [[instancenamingrules.MergeWith]] : Ajoute les règles de nom d'une autre liste
- [[form.PlayerKnows]] : Dit si le joueur connaît cette fiche (recette, etc.)
- [[formlist.RemoveAddedForm]] : Enlève une fiche ajoutée par script
- [[objectreference.RemoveKeyword]] : Enlève un mot-clé
- [[objectreference.ResetKeyword]] : Remet un mot-clé dans son état d'origine
- [[formlist.Revert]] : Remet la liste d'origine
- [[leveledactor.Revert]] : Remet la liste d'origine
- [[leveleditem.Revert]] : Remet la liste d'origine
- [[leveledspell.Revert]] : Remet la liste d'origine
- [[utility.SetINIBool]] : Change un réglage INI vrai ou faux
- [[utility.SetINIFloat]] : Change un réglage INI à virgule
- [[utility.SetINIInt]] : Change un réglage INI entier
- [[utility.SetINIString]] : Change un réglage INI en texte
- [[globalvariable.SetValue]] : Change une variable globale
- [[form.StartObjectProfiling]] : Commence à mesurer les scripts de cet objet (**Vide**)
- [[form.StopObjectProfiling]] : Arrête cette mesure (**Vide**)
- [[game.GetDataFloat]] : Lit un nombre à virgule dans un fichier de données (**Absente**)
- [[game.GetDataFloats]] : Lit une liste de nombres à virgule dans un fichier de données (**Absente**)
- [[game.GetDataInt]] : Lit un entier dans un fichier de données (**Absente**)
- [[game.GetDataInts]] : Lit une liste d'entiers dans un fichier de données (**Absente**)
- [[game.GetDataString]] : Lit un texte dans un fichier de données (**Absente**)
- [[game.GetDataStrings]] : Lit une liste de textes dans un fichier de données (**Absente**)
- [[waveencountertype.GetSpawnGroupCurveTable]] : Donne la courbe des groupes qui apparaissent (**Absente**)
- [[curvetable.GetValueAt]] : Donne la valeur de la courbe à un point (**Absente**)
- [[curvetable.HasValueAt]] : Dit si la courbe a une valeur à ce point (**Absente**)
