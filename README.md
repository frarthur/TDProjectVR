<p align="right"><a href="README.fr.md"><kbd>&nbsp;🇫🇷&nbsp;Français</kbd></a></p>

# VR Tower Defense

Tower defense game for mobile VR (Google Cardboard and similar) built with Unity. Enemies walk toward a castle; the player damages them by looking at them and can tap the screen to boost damage. The in-game interface is in French.

## Features

- Gaze-based combat: the center reticle damages the targeted enemy
- Tap boost: triples damage while the screen is pressed
- Four difficulty levels: Facile, Normal, Difficile, Personnalisé
- Automatic health bars for enemies, castle HUD and game over screen
- Gyroscope camera control for mobile VR, mouse fallback in the editor
- Main menu with difficulty presets and custom settings

## Requirements

- Unity with the Universal Render Pipeline, Input System and uGUI
- A device with a gyroscope for VR, or a PC for editor testing

## Installation

The repository holds the C# scripts and Unity assets (scenes, `Enemy` prefab, materials, URP settings) but no `ProjectSettings/` or `Packages/` folder. Create a Unity project with the Input System package, then copy the scripts and assets into it.

Use **VR Tower Defense > Setup Layers and Tags** from the Unity menu to create the `Castle` tag and `Enemy` layer.

## Usage

Play mode starts paused on the main menu: **JOUER**, **PARAMÈTRES**, **QUITTER**. The settings panel offers the three difficulty presets and sliders for castle HP, enemy HP, player and enemy damage, and spawn interval.

In game, aim the reticle at an enemy to damage it continuously; press or click to triple the damage. If an enemy reaches the castle, the castle loses HP; at zero HP the game is over.

Scene checklist:

- `Main Camera` with `LookRaycaster` (and `GyroCamera` for VR)
- `GameManager` object with `GameManager`
- `Castle` object with the `Castle` tag, a trigger collider and `CastleHealth`
- One or more `EnemySpawner` objects with the `Enemy` prefab assigned
- `Enemy` prefab on the `Enemy` layer, with `EnemyMovement`, `EnemyHealth` and a trigger collider
