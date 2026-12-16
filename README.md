<img width="1046" height="536" alt="image" src="https://github.com/user-attachments/assets/8a51fa28-5ae7-41f1-a7ad-5c5b3dcb9d3c" /># Hazelwood - Computer Science A-level NEA

A 2D pixel exploration and quest game built in Python using Pygame. The project follows the story of Hazelwood, a quiet village with NPC interactions, quests, atmospheric ambience, and a final challenge sequence.

<img width="1046" height="536" alt="image" src="https://github.com/user-attachments/assets/05acdb86-32c9-4961-bd52-c1dba38790ba" />
<img width="1046" height="537" alt="image" src="https://github.com/user-attachments/assets/45a8f889-6c97-4936-9a6e-43c5f125f6a2" />
<img width="1046" height="537" alt="image" src="https://github.com/user-attachments/assets/c58e9df4-1da5-4130-a74c-d2b07a716877" />


## Overview

This project focuses on:

- interactive gameplay using tile-based world exploration
- NPC dialogue and quest progression
- environmental storytelling and world-building
- day/night cycle and ambient effects
- audio and menu systems
- a complete playable game loop with menus, settings, and pause states

## Features

- Village exploration and movement across a large map
- NPC interaction and quest-based progression
- Final quest sequence with a different gameplay mood
- Day/night cycle and atmospheric overlays
- Audio effects and background music
- Pause menu, settings menu, and player guide
- Screenshot/gallery system
- Zen mode for relaxed exploration

## Requirements

To run the project locally, make sure you have:

- Python 3.9+
- pygame
- Pillow

Install the dependencies with:

```bash
pip install pygame pillow
```

## How to run

From the project folder, run:

```bash
python main.py
```

If you are on Windows and Python is installed but not in PATH, you can use:

```powershell
py main.py
```

## Controls

- WASD or arrow keys: move the player
- E: interact with NPCs or objects
- Esc: pause menu
- Mouse: menu buttons and UI interaction

## Project structure

- `main.py` – main game loop and setup
- `constants.py` – global game constants and settings
- `character.py` – player and NPC logic
- `world.py` – map and world management
- `items.py` – collectible and interaction objects
- `button.py` – UI button functionality
- `particles.py` – visual effects
- `assets/` – images, fonts, sound, and game resources
- `maps/` – CSV and tilemap data

## Notes

This project is designed as a standalone desktop game and is best run from the project directory so the asset paths resolve correctly.

## License

This project is for educational use as part of the NEA submission. See the project files and assets for any specific licensing or usage notes.
