# Celeste Clone



## Run it

You need Python, pygame, and pytmx:

```
pip install pygame pytmx
```

Then run it from the project folder:

```
python code/main.py
```

## Controls

| Key | Does |
| --- | --- |
| Left / Right arrows | Move |
| Up arrow | Jump |
| Down arrow | Crouch |
| Space | Grab a wall and climb |
| X | Dash |



## How it's put together

- `code/main.py` — sets up the window and runs the loop
- `code/player.py` — all the movement and state
- `code/level.py` — builds the level, handles death and respawn
- `code/settings.py` — screen size, tile size, animation speeds
- `code/support.py` — loads the images

Levels are drawn in [Tiled](https://www.mapeditor.org/) and loaded from `data/maps`.

The game renders at 320×180 and scales up 5×, which is what gives it the pixel look.
