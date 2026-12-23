# YouTube-Claude-Animation-Video
this is system for building vidoe kits and store 

# Toon Kit Factory

## Go live (once)
1. Create a new **public** repo.
2. Add file → Upload files → `index.html` and `README.md`. Commit.
3. Add file → Create new file → name it `.nojekyll`, leave it empty, commit.
4. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
5. Open the Pages link shown there.

## Connect saving
1. GitHub → Settings → Developer settings → Fine-grained token.
2. Limit it to this repo, permission **Contents: read and write**.
3. In the site: GitHub (top) → enter owner, repo, branch, token → Save settings → **Push everything not in repo yet**.

The token is forgotten when the browser session ends. Never put it in a file.
Palettes and extra files are pushed with their own buttons on those pages.
Everything in a public repo is visible to anyone.

## Make a video kit
1. Create: describe → copy prompt → paste the AI's code → Preview → Save to GitHub.
2. Palette: pick colors → Save to GitHub.
3. Export: copy the list request to Claude → paste its JSON → Check → build or download the zip.

