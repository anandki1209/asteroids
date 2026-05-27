# Asteroids Game

A classic Asteroids arcade game implementation in Python using Pygame.

## Overview

This is a recreation of the classic Asteroids arcade game where players control a spaceship and destroy incoming asteroids by shooting them. The game features collision detection, asteroid splitting mechanics, and event logging for gameplay analysis.

## Features

- **Player Control**: Navigate and rotate your spaceship using keyboard controls
- **Shooting Mechanics**: Destroy asteroids by firing shots with cooldown management
- **Asteroid Physics**: Asteroids spawn randomly and split into smaller pieces when hit
- **Collision Detection**: Game ends when the player collides with an asteroid
- **Event Logging**: Tracks gameplay events (shots fired, asteroids destroyed, etc.) in JSON format
- **Configurable Game Parameters**: All game settings can be easily adjusted through `constants.py`

## Installation

### Prerequisites
- Python 3.13 or higher
- uv (Python package manager)

### Setup

1. Clone the repository:
```bash
git clone https://github.com/anandki1209/asteroids.git
cd asteroids
```

2. Install dependencies:
```bash
uv sync
```

Or if using pip directly:
```bash
pip install pygame==2.6.1
```

## Usage

Run the game:
```bash
python main.py
```

## Controls

| Key | Action |
|-----|--------|
| **W** | Move Forward |
| **S** | Move Backward |
| **A** | Rotate Left |
| **D** | Rotate Right |
| **SPACE** | Shoot |
| **CLOSE WINDOW** | Exit Game |

## Game Mechanics

### Player
- Represented as a triangle in the center of the screen
- Can rotate 360 degrees
- Can move forward and backward
- Fires shots with a 0.3-second cooldown between shots

### Asteroids
- Spawn randomly on screen
- Move with random velocities
- Split into two smaller asteroids when hit (except at minimum size)
- Game ends if player collides with an asteroid

### Shots
- Travel in the direction the player is facing
- Destroyed when they hit an asteroid
- Have a maximum speed of 500 pixels/second

## Game Configuration

Edit `constants.py` to customize game parameters:

```python
SCREEN_WIDTH = 1280                    # Game window width
SCREEN_HEIGHT = 720                    # Game window height
PLAYER_RADIUS = 20                     # Player ship size
PLAYER_TURN_SPEED = 300                # Rotation speed (degrees/second)
PLAYER_SPEED = 200                     # Movement speed (pixels/second)
PLAYER_SHOOT_SPEED = 500               # Shot speed (pixels/second)
PLAYER_SHOOT_COOLDOWN_SECONDS = 0.3    # Time between shots
ASTEROID_MIN_RADIUS = 20               # Minimum asteroid size
ASTEROID_KINDS = 3                     # Number of asteroid size variants
ASTEROID_SPAWN_RATE_SECONDS = 0.8      # How often asteroids spawn
```

## Project Structure

```
├── main.py                 # Main game loop and initialization
├── player.py               # Player class implementation
├── asteroid.py             # Asteroid class and splitting logic
├── asteroidfield.py        # Asteroid spawning system
├── shot.py                 # Shot/projectile class
├── circleshape.py          # Base collision detection class
├── constants.py            # Game configuration constants
├── logger.py               # Event logging system
├── pyproject.toml          # Project metadata
├── .python-version         # Python version specification
└── game_events.jsonl       # Log file with gameplay events
```

## Code Architecture

### Core Classes

**CircleShape** (`circleshape.py`)
- Base class for all circular game objects
- Handles collision detection between circles

**Player** (`player.py`)
- Extends CircleShape
- Manages rotation, movement, and shooting
- Tracks shot cooldown timer

**Asteroid** (`asteroid.py`)
- Extends CircleShape
- Implements asteroid splitting logic
- Handles asteroid rendering and physics updates

**Shot** (`shot.py`)
- Extends CircleShape
- Represents player projectiles

**AsteroidField** (`asteroidfield.py`)
- Manages spawning of asteroids on screen
- Controls spawn timing and frequency

## Event Logging

The game logs gameplay events to `game_events.jsonl`:
- `player_hit`: Player collides with asteroid
- `asteroid_shot`: Asteroid is hit by a shot
- `asteroid_split`: Asteroid splits into smaller pieces

## Development

### Dependencies
- **pygame**: 2.6.1 - Game development library

### Python Version
- Python 3.13+

## License

This project is open source and available under the MIT License.

## Author

Created by anandki1209

## Tips for Playing

1. Keep moving! Asteroids spawn randomly and can appear anywhere
2. Time your shots carefully - you have a cooldown period between shots
3. Destroy large asteroids to create multiple smaller ones, giving you more points and target variety
4. Use rotation to face threats before moving toward them
5. Watch the corners and edges - asteroids can spawn there

Enjoy the game!
