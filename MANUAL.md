# RK Memory Game : manuel d'instructions

## Table des matières

1. [But du jeu](#1-but-du-jeu)
2. [Configuration requise et lancement](#2-configuration-requise-et-lancement)
3. [Première partie](#3-première-partie)
4. [Modes de jeu](#4-modes-de-jeu)
5. [Difficulté et durée](#5-difficulté-et-durée)
6. [Pointage, combos et étoiles](#6-pointage-combos-et-étoiles)
7. [Trophées](#7-trophées)
8. [Records et statistiques](#8-records-et-statistiques)
9. [Pause, sauvegarde et fermeture](#9-pause-sauvegarde-et-fermeture)
10. [Personnalisation](#10-personnalisation)
11. [Menus et raccourcis clavier](#11-menus-et-raccourcis-clavier)
12. [Fichiers du jeu](#12-fichiers-du-jeu)
13. [Dépannage](#13-dépannage)
14. [Astuces](#14-astuces)

---

## 1. But du jeu

Les cartes sont posées face cachée. Retournez-en deux à chaque coup :

- **Elles sont identiques** : la paire est trouvée et reste visible.
- **Elles sont différentes** : elles se retournent de nouveau. Retenez leur position !

La partie est gagnée quand toutes les paires sont trouvées avant la fin du temps.

## 2. Configuration requise et lancement

- Windows avec **.NET Framework 4.7.2** ou plus récent.
- Pour compiler à partir du code source : Visual Studio avec le développement de bureau .NET.

Lancez l'exécutable du jeu (`PussyMemoryGame.exe`). Placez-le dans un dossier où vous avez le droit d'écrire (Documents, par exemple), car le jeu enregistre vos données à côté de lui.

## 3. Première partie

1. Choisissez un mode et une difficulté dans le menu **Options**.
2. Cliquez sur **Nouvelle partie** (ou `F2`).
3. Cliquez sur une carte. **La minuterie démarre seulement à ce premier coup** : vous pouvez prendre votre temps avant.
4. Trouvez toutes les paires.
5. Un écran de fin affiche le résultat, le temps, les coups, les paires et le pointage.

Pendant les **10 dernières secondes**, la minuterie devient rouge et un tic-tac se fait entendre.

### Jouer au clavier

Les **flèches** déplacent la sélection, **Entrée** ou **Espace** retourne la carte, **Échap** met en pause.

### Les boutons principaux

| Bouton | Action |
|---|---|
| Nouvelle partie | Recommence avec les réglages actuels |
| Pause | Arrête le temps (actif après le premier coup) |
| Sauvegarder | Enregistre la partie en cours |
| Quitter | Ferme le jeu |

## 4. Modes de jeu

Menu **Options > Mode**.

### Solo
Vous contre la montre. Le mode classique.

### 2 joueurs
Les joueurs jouent à tour de rôle sur le même ordinateur.

- Une paire trouvée : le même joueur rejoue.
- Une erreur : c'est au tour de l'autre.
- Le joueur qui a le plus de paires gagne. L'égalité est possible.

La minuterie est commune aux deux joueurs.

### Progression
10 niveaux de plus en plus difficiles. Réussir un niveau débloque le suivant.

| Niveau | Cartes | Temps | 3 étoiles (coups max.) | 2 étoiles (coups max.) |
|:-:|:-:|:-:|:-:|:-:|
| 1 | 8 | 45 s | 7 | 9 |
| 2 | 12 | 60 s | 10 | 14 |
| 3 | 12 | 45 s | 10 | 14 |
| 4 | 16 | 75 s | 13 | 18 |
| 5 | 16 | 60 s | 13 | 18 |
| 6 | 20 | 90 s | 16 | 22 |
| 7 | 20 | 75 s | 16 | 22 |
| 8 | 24 | 105 s | 20 | 27 |
| 9 | 24 | 90 s | 20 | 27 |
| 10 | 24 | 75 s | 20 | 27 |

Au-delà du nombre de coups pour 2 étoiles, vous obtenez 1 étoile. Vous pouvez rejouer un niveau débloqué avec **Options > Niveau** pour améliorer vos étoiles : votre meilleur résultat est conservé.

### Sans fin
Chaque plateau terminé en amène un nouveau, avec **4 cartes de plus**, jusqu'à 24. La série commence à la difficulté choisie et n'a pas de limite de temps.

> **Important :** pour inscrire votre pointage aux records, terminez la série avec **Partie > Terminer la série** (`Ctrl+T`) ou avec le bouton de l'écran de pause.

### Défi du jour
Un plateau de **16 cartes** à réussir en **90 secondes**.

- La disposition est la même pour tous les joueurs à une date donnée.
- Il utilise toujours les symboles classiques (vos images et vos packs sont ignorés).
- Vous pouvez le recommencer autant de fois que vous voulez.

## 5. Difficulté et durée

**Difficulté** (Solo, 2 joueurs, Sans fin) :

| Difficulté | Cartes | Paires |
|---|:-:|:-:|
| Facile | 8 | 4 |
| Normal | 12 | 6 |
| Moyen | 16 | 8 |
| Difficile | 20 | 10 |
| Expert | 24 | 12 |

**Durée** (Solo et 2 joueurs) : 30, 60, 90 ou 120 secondes, ou **Sans limite**.

Changer une règle pendant une partie vous demande de confirmer l'abandon.

## 6. Pointage, combos et étoiles

### Calcul du pointage

> **Pointage = (paires × 100) + bonus de combo − (coups × 5) + (secondes restantes × 10)**

Le pointage ne descend jamais sous zéro. En mode **Sans fin**, le temps ne compte pas : on additionne les paires de tous les plateaux.

### Combos

Des paires trouvées d'affilée rapportent un bonus qui grossit :

| Paire consécutive | Bonus |
|:-:|:-:|
| 1re | 0 |
| 2e | +50 |
| 3e | +100 |
| 4e | +150 |

Une erreur remet la série à zéro.

**Exemple :** 6 paires en 8 coups, avec 3 paires d'affilée (+50, +100) et 20 secondes restantes :
600 + 150 − 40 + 200 = **910 points**.

## 7. Trophées

Consultez-les avec **Partie > Trophées** (`Ctrl+B`).

| Trophée | Comment l'obtenir |
|---|---|
| Première victoire | Gagner une partie |
| En feu | Trouver 5 paires d'affilée |
| Sans erreur | Trouver 10 paires sans erreur |
| Mémoire parfaite | Gagner sans erreur (12 cartes ou plus) |
| Éclair | Gagner en moins de 30 s (12 cartes ou plus) |
| Expert | Gagner avec 24 cartes |
| Marathon | Terminer 5 plateaux en mode Sans fin |
| Défi relevé | Réussir un défi du jour |
| Constellation | Obtenir 3 étoiles sur tous les niveaux |
| Habitué | Gagner 10 parties |

## 8. Records et statistiques

Ouvrez **Partie > Records** (`Ctrl+R`).

- **Top 10**, avec des filtres par mode et par difficulté.
- Date et heure de chaque record.
- **Statistiques** : nombre de parties, pourcentage de victoires, meilleur temps (choisissez une difficulté), paires réussies et erreurs, coups par paire.

**Réinitialiser les statistiques** (menu Partie) efface les statistiques et les records. Les trophées, la progression, la sauvegarde et les packs sont conservés.

## 9. Pause, sauvegarde et fermeture

### Pause
`Ctrl+P`, `Échap` ou le bouton **Pause**. Les cartes sont masquées pour empêcher de les mémoriser. Réduire la fenêtre met aussi le jeu en pause.

### Sauvegarder et charger
- **Sauvegarder** : `Ctrl+S`.
- **Charger** : `Ctrl+O`. Le temps repart au prochain coup.

> Il y a **un seul emplacement** de sauvegarde : une nouvelle sauvegarde remplace la précédente.

### Quitter
`Ctrl+Q`. Si la partie en cours n'est pas sauvegardée, le jeu vous propose de le faire.

## 10. Personnalisation

Toutes les options sont dans le menu **Options**.

### Thèmes
Classique, Sombre, Océan, Forêt, Bonbon ou **Système (Windows)**, le choix par défaut, qui suit le thème de Windows. Changer de thème n'interrompt pas la partie.

### Langue
Français ou English.

### Effets sonores
Réglez le **Volume des effets** avec le curseur. À 0, les sons sont coupés.

**Sons personnalisés (facultatif) :** créez un dossier `sounds` à côté de l'exécutable et placez-y des fichiers nommés `flip.wav`, `match.wav`, `combo.wav`, `wrong.wav`, `win.wav`, `lose.wav` ou `tick.wav`.

### Musique d'ambiance
Aucune (par défaut), **Nuit mystique**, **Forêt enchantée**, **Cristaux**, ou votre propre fichier `.mp3`, `.wav` ou `.wma` avec **Choisir un fichier…**. La musique a son propre curseur de volume.

### Packs de symboles
Dans **Pack de symboles**, vous pouvez créer, modifier ou supprimer vos packs. Un pack demande :

- au moins **12 symboles différents** ;
- un nom d'au plus **30 caractères**, sans le signe `=`.

### Vos images sur les cartes
1. Choisissez **Mes images** (`Ctrl+I`).
2. Sélectionnez des fichiers `.png`, `.jpg`, `.jpeg`, `.bmp` ou `.gif`.
3. Prenez au moins **autant d'images qu'il y a de paires** (12 au maximum sont utilisées).

Pour revenir aux symboles, utilisez l'option située juste sous **Mes images**.

## 11. Menus et raccourcis clavier

| Raccourci | Action |
|---|---|
| `F1` | À propos |
| `F2` | Nouvelle partie |
| `Ctrl+P` ou `Échap` | Pause / Reprendre |
| `Ctrl+T` | Terminer la série (Sans fin) |
| `Ctrl+S` | Sauvegarder la partie |
| `Ctrl+O` | Charger la partie |
| `Ctrl+R` | Records et statistiques |
| `Ctrl+B` | Trophées |
| `Ctrl+I` | Mes images |
| `Ctrl+Q` | Quitter |
| Flèches | Se déplacer entre les cartes |
| `Entrée` / `Espace` | Retourner la carte |

La page **À propos** (menu Aide) donne accès au [site web](https://raiderknight.com) et au [forum](https://forums.raiderknight.com).

## 12. Fichiers du jeu

Vos données sont dans le dossier `MemoryGameData`, à côté de l'exécutable.

| Fichier | Contenu |
|---|---|
| `preferences.txt` | Vos réglages |
| `partie.sav` | La partie sauvegardée |
| `records.txt` | Les records |
| `stats.txt` | Les statistiques |
| `trophees.txt` | Les trophées |
| `progression.txt` | Les étoiles par niveau |
| `packs.txt` | Vos packs de symboles |

**Astuce :** copiez ce dossier pour sauvegarder vos progrès ou les transférer sur un autre ordinateur.

## 13. Dépannage

| Problème | Solution |
|---|---|
| Aucun effet sonore | Vérifiez le volume des effets dans Options et le mélangeur de volume de Windows |
| « Impossible de lire cette musique » | Vérifiez que le fichier existe toujours et que Windows peut le lire, ou essayez un `.wav` |
| « Pas assez d'images » | Sélectionnez plus d'images ou baissez la difficulté |
| « Images introuvables » au chargement | Les images ont été déplacées : la partie utilise les symboles |
| Réglages ou records non conservés | Déplacez le jeu dans un dossier où vous avez le droit d'écrire |
| La minuterie ne démarre pas | C'est normal : elle démarre à la première carte retournée |
| Le bouton Pause est grisé | Il s'active après le premier coup |
| Record absent en mode Sans fin | Terminez la série avec `Ctrl+T` |

## 14. Astuces

- Explorez le plateau dans le même ordre : les positions se retiennent mieux.
- Avant de retourner une carte connue, retournez d'abord une carte inconnue. Vous pourrez alors compléter la paire ou apprendre une nouvelle position.
- Visez les combos : quand vous connaissez plusieurs paires, enchaînez-les.
- Profitez du temps avant le premier coup : la minuterie ne tourne pas encore.

---

*RK Memory Game, par RaiderKnight*
