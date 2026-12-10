# The Battle of Gettysburg

An interactive, full-screen historical atlas of the Battle of Gettysburg (July 1–3, 1863), by Daniel Pippin. Made with Flourish.

Move through the scenes with the arrow buttons or the left and right arrow keys. On a phone, swipe left or right.

## Running it

The map data is built into `index.html`; the terrain and campaign images are in `data/` and the archival pictures in `img/`. Keep those folders next to `index.html`. No API key or server is needed: the page works on GitHub Pages and also opens directly from your computer.

**GitHub Pages:** push this folder to a repository, then go to **Settings → Pages**, choose **Deploy from a branch**, and select the branch and the root folder (`/`). The site will appear at `https://<your-username>.github.io/<repository-name>/`.

**On your own computer:** double-click `index.html`.

## Contents

- `index.html` — the page (all styles and scripts are inside it)
- `data/` — terrain and campaign relief images
- `img/` — archival photographs, drawings, maps and portraits

## Sources and credits

- Terrain: USGS 3D Elevation Program lidar.
- Roads, woods, fences, buildings and cemetery outlines: © OpenStreetMap contributors, available under the Open Database License (ODbL).
- Rivers, coast and state lines on the campaign map: Natural Earth.
- Archival images: Library of Congress, National Archives and other public-domain collections, credited on each scene.
- Cover painting: supplied by the author.
- The full list of historical sources is on the last scene of the atlas.
