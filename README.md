# Dungeon Delver

A terminal roguelike written in Python. You pick a hero name and work your way down five floors of a dungeon. Floors 1 to 4 are a shuffled mix of fights, treasure rooms, and rest spots. Floor 5 ends with a dragon.

In a fight you can attack, drink a potion, or try to flee. Winning fights earns experience and gold, and leveling up raises your max HP, attack, and defense. You have one life.

The interface is built with [Rich](https://github.com/Textualize/rich).

## Play

```bash
pip install -r requirements.txt
python main.py
```

In a fight:

- `A` attack
- `P` drink a potion
- `F` flee

## Tests

```bash
pytest
```

## Layout

- `main.py`: game loop, combat, and room handling
- `game/player.py`: player stats, healing, potions, and leveling
- `game/enemies.py`: enemy types and which floors they appear on
- `game/combat.py`: damage calculations
- `game/dungeon.py`: room types and floor generation
- `game/ui.py`: all terminal display code
- `tests/`: unit tests for the player and combat logic
