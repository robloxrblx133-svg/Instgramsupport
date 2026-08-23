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
   - `assets/monster.glb` — replaces the creature (best around human height; it will be auto-resized to ~2.2 units tall; the model should face **+Z**; if the file contains an animation, the first one plays automatically)
   - `assets/fuse.glb` — replaces the collectible fuses
3. Run the game through a local server (`python3 -m http.server 8080`, then open http://localhost:8080). Browsers block loading model files when you just double-click `index.html`.

If a file is missing or broken, the game silently keeps using its built-in models.
