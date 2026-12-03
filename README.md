![Écran d'accueil](entree.png)

# GxGeo Reloaded

**Émulateur Neo Geo pour Nintendo Wii**, basé sur GxGeo (lui-même issu de GnGeo), avec une interface entièrement refaite, un meilleur confort de jeu et une meilleure compatibilité.

## En images

| Sélection des jeux | Configuration |
|---|---|
| ![Sélection](selection.png) | ![Configuration](configuration.png) |

| Menu pause (touche HOME) | Fermeture |
|---|---|
| ![Pause](pause.png) | ![Fermeture](fermeture.png) |

## Ce qui change par rapport à GxGeo

**Interface**
- Page d'accueil et page de fin animées, avec musique
- Liste des jeux triée, capture d'écran du jeu, favoris, nombre de parties jouées
- Écran de configuration avec aide intégrée
- Français, anglais, espagnol, italien, allemand (fichiers texte modifiables)

**Jeux**
- Compatibilité élargie, y compris les gros jeux (KOF 99, Metal Slug 3 & 4 …)
- Chargement rapide, roms lisibles depuis la carte SD, un disque ou une clé USB
- Ajout simple de versions alternatives ou décryptées par fichier `.rc`
- Plus de messages d'erreur bloquants : les problèmes sont notés dans `erreur.txt`

**En jeu**
- Menu pause : sauvegarde et chargement d'état (5 emplacements par jeu), capture d'écran, retour à la liste
- Journal de diagnostic optionnel (`trace`) pour aider à analyser un problème

## Installation
1. Copier le dossier `apps` sur la carte SD, puis le dossier `gxgeo_reloaded`.
2. Placer les fichiers BIOS dans `gxgeo_reloaded/bios` et les roms dans `gxgeo_reloaded/roms`.
3. Lancer depuis le Homebrew Channel.

Les roms et le BIOS **ne sont pas fournis**.

## Crédits
- **GxGeo Reloaded** : Stéphane Joffre
- **GxGeo** : Matt Jeffery
- **GnGeo** : Mathieu Péponas, Espinetes, Tatu Kilappa (port PPC), Ugenn
- Starscream (Neill Corlett), Generator (James Ponder), Raze (Richard Mitton), Z80 du projet MAME, YM2610 (Tatsuyuki Satoh)

## Licence
Dérivé de GxGeo & GnGeo, distribué sous licence **GNU GPL v2** (voir `COPYING`).
