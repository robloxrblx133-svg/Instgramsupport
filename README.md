# Instgramsupport

Home of **THE HOLLOW** — a browser-based 3D horror game built with Three.js. No build step, no dependencies to install.

## Play

Open `index.html` in any modern desktop browser (or serve the folder with any static file server):

```sh
npx serve .
# or
python3 -m http.server 8080
```

## How to play

You are trapped in the halls of Blackreach Asylum. Find and restore **6 fuses** scattered through the procedurally generated maze, then escape through the red EXIT door — before the thing hunting you catches you.

- **WASD** — move
- **Mouse** — look
- **Shift** — sprint (loud — it hears you)
- **F** — toggle flashlight
- **E** — interact

The flashlight flickers when it is near. Listen for growls, whispers, and your own heartbeat.

## Use your own 3D models (.glb)

You can replace the built-in monster and fuse with your own GLB models:

1. In the game folder, create a folder named `assets`.
2. Put your model inside it and name it exactly:
   - `assets/monster.glb` — replaces the creature (best around human height; it will be auto-resized to ~2.2 units tall; the model should face **+Z**)
   - `assets/fuse.glb` — replaces the collectible fuses
3. Run the game through a local server (`python3 -m http.server 8080`, then open http://localhost:8080). Browsers block loading model files when you just double-click `index.html`.

### Animations

If your monster `.glb` contains animation clips, they are detected automatically by clip name (case doesn't matter):

| The game plays... | ...when it finds a clip named like | Monster state |
|---|---|---|
| **Walk** | `walk`, `stalking`, `sneak`, `creep` | roaming / searching |
| **Run** | `run`, `sprint`, `chase`, `fast` | actively chasing you |
| **Attack** | `attack`, `hit`, `slash`, `strike`, `bite` | catching you (plays once) |
| **Search** | `search`, `look`, `inspect`, `scan`, `prowl` | lost sight of you (plays once) |
| **Scream** | `scream`, `roar`, `growl`, `taunt`, `shout`, `yell` | random creepy taunts while it prowls (plays once) |
| **Idle** | `idle`, `breath` | fallback |

You can include any subset — e.g. just walk+run+attack is fine; missing clips are skipped gracefully. One-shot clips (attack/search/scream) play through once, then automatically return to the movement animation. Transitions are crossfaded.

If a file is missing or broken, the game silently keeps using its built-in models.

