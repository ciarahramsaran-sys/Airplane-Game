# Airplane-Game from pathlib import Path
import shutil, zipfile

source = Path("/mnt/data/airplane_shooting_game.py")
repo = Path("/mnt/data/airplane-shooting-game")
repo.mkdir(exist_ok=True)

# Main game file
shutil.copy2(source, repo / "main.py")

# Include the supplied optional graphics when available
for asset_name in ("enemy.svg", "b.svg"):
    asset = Path("/mnt/data") / asset_name
    if asset.exists():
        shutil.copy2(asset, repo / asset_name)

readme = """# Airplane Shooting Game

A beginner-friendly airplane shooting game made with Python and Pygame.

## Features

- Move the airplane left and right.
- Shoot bullets at the enemy.
- Earn one point for each hit.
- The enemy gets faster as your score increases.
- Game over when the enemy reaches the player's area.
- Press **R** to restart.

## Controls

| Key | Action |
| --- | --- |
| Left Arrow / A | Move left |
| Right Arrow / D | Move right |
| Space | Shoot |
| R | Restart after game over |

## Requirements

- Python 3
- Pygame Community Edition (`pygame-ce`)

## Run the game on your computer

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Install the game library:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Start the game:

   ```bash
   python main.py
   ```

The game uses the included `enemy.svg` and `b.svg` images if they are supported by your Pygame installation. If an image cannot be loaded, the game draws a simple shape instead.

## GitHub note

GitHub stores and displays the project files; it does not run this desktop Pygame game directly on the repository page. To play it, run it locally on your computer or in a compatible desktop/cloud environment with a graphical display.
"""
(repo / "README.md").write_text(readme, encoding="utf-8")
(repo / "requirements.txt").write_text("pygame-ce\n", encoding="utf-8")
(repo / ".gitignore").write_text(
    "__pycache__/\n*.py[cod]\n.venv/\nvenv/\n.DS_Store\n",
    encoding="utf-8"
)

zip_path = Path("/mnt/data/airplane-shooting-game-github.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as zf:
    for p in repo.rglob("*"):
        if p.is_file():
            zf.write(p, p.relative_to(repo.parent))

print("Repository folder:", repo)
print("ZIP created:", zip_path)
print("Files:", ", ".join(p.name for p in repo.iterdir()))

