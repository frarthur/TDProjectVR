<p align="right"><a href="README.md"><kbd>&nbsp;🇬🇧&nbsp;English</kbd></a></p>

# VR Tower Defense

Jeu de tower defense pour la VR mobile (Google Cardboard et équivalents) développé avec Unity. Les ennemis avancent vers un château ; le joueur les blesse en les regardant et peut taper l'écran pour augmenter ses dégâts. L'interface du jeu est en français.

## Fonctionnalités

- Combat au regard : le réticule central blesse l'ennemi ciblé
- Boost au tap : dégâts triplés tant que l'écran est pressé
- Quatre niveaux de difficulté : Facile, Normal, Difficile, Personnalisé
- Barres de vie automatiques, HUD du château et écran de game over
- Caméra au gyroscope en VR mobile, repli souris dans l'éditeur
- Menu principal avec préréglages de difficulté et réglages personnalisés

## Prérequis

- Unity avec Universal Render Pipeline, Input System et uGUI
- Un appareil avec gyroscope pour la VR, ou un PC pour les tests dans l'éditeur

## Installation

Le dépôt contient les scripts C# et les assets Unity (scènes, prefab `Enemy`, matériaux, réglages URP) mais pas de dossier `ProjectSettings/` ni `Packages/`. Créez un projet Unity avec le paquet Input System, puis copiez-y les scripts et les assets.

Utilisez **VR Tower Defense > Setup Layers and Tags** dans le menu Unity pour créer le tag `Castle` et le layer `Enemy`.

## Utilisation

Le mode Play démarre en pause sur le menu principal : **JOUER**, **PARAMÈTRES**, **QUITTER**. Le panneau des paramètres propose les trois préréglages de difficulté et des curseurs pour les PV du château, les PV des ennemis, les dégâts du joueur et des ennemis, et l'intervalle d'apparition.

En jeu, visez un ennemi avec le réticule pour le blesser en continu ; pressez ou cliquez pour tripler les dégâts. Si un ennemi atteint le château, celui-ci perd des PV ; à zéro, la partie est terminée.

Liste de contrôle pour la scène :

- `Main Camera` avec `LookRaycaster` (et `GyroCamera` pour la VR)
- Objet `GameManager` avec `GameManager`
- Objet `Castle` avec le tag `Castle`, un collider trigger et `CastleHealth`
- Un ou plusieurs objets `EnemySpawner` avec le prefab `Enemy` assigné
- Prefab `Enemy` sur le layer `Enemy`, avec `EnemyMovement`, `EnemyHealth` et un collider trigger
