# Below the Brine

A browser-based survival horror game built with HTML, CSS, and Three.js.

## Run locally

Serve this folder with any static web server, then open the local address it provides. For example, with Python:

```powershell
python -m http.server 8000
```

Open `http://localhost:8000` in a modern browser. Click **Begin Expedition** to start.

## Publish with GitHub Pages

1. Create a GitHub repository.
2. Upload **all files in this folder** to the repository root, keeping the filenames and folder layout unchanged.
3. In the repository, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
5. Open the published Pages URL after the deployment finishes.

There is no build step. The game loads its scripts and audio assets using relative paths, so keep them beside `index.html`.

## Included files

- `index.html` — game and interface
- `three.min.js` — Three.js runtime
- `gunshot-audio-data.js` — embedded gunshot audio fallback
- Audio files — game sound effects
- `THREE-LICENSE.txt` — Three.js license
