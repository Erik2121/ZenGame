# ZenGame

A 2D side-scrolling platformer in Python. You guide a robot through an industrial level, climbing ladders, collecting points and dodging spikes and saw blades. Made as my high school certification project in 2021.

![The full ZenGame level](docs/level.png)

**Built with:** Python, [Arcade](https://api.arcade.academy/) (OpenGL-based 2D library), [Tiled](https://www.mapeditor.org/) map editor

## How it works

The whole game is about 240 lines in [`main.py`](main.py).

- **The level is data, not code.** It is a 50×17 tile map made in Tiled. Each layer has a role (ground, ladders, pickups, hazards), so the level can be redesigned without touching Python.
- **The camera has a dead zone.** The view only scrolls when the robot gets within 66 px of a screen edge, so small movements don't shake the picture.
- **The starfield loops forever.** Two copies of each star layer scroll down and jump back to the top once off screen. The layers move at different speeds for depth, scaled by frame time so the speed is the same on any machine.
- **Stars are drawn in batches.** There are 1,200 of them, grouped into four shape lists instead of being drawn one by one.
- **Collisions use spatial hashing**, so the robot is checked against nearby tiles rather than the entire map.

Gravity, jumping and ladder movement come from Arcade's built-in platformer physics engine.

## Run it

Requires **Python 3.9**: Arcade 2.5 depends on package versions that don't support newer releases.

```
git clone https://github.com/Erik2121/ZenGame-v2.git
cd ZenGame-v2
pip install -r requirements.txt
python main.py
```

| Key | Action |
| --- | --- |
| ← → | Move |
| Space | Jump |
| ↑ ↓ | Climb |
| Esc | Quit |

Pickups give 1 or 5 points; hazards take 4 of your 10 life. On screen, *Viata* is life and *Puncte* is points (Romanian).

## Not done yet

- There is no win or game-over state, so life can drop below zero.
- There is only one level.

