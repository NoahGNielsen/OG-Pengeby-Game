# Pengeby

*[Læs på dansk](README.da.md)*

This is the original (OG) **Pengeby** game from **Danske Bank**: the browser game where kids earn money by doing jobs around town and learn how to spend and save it.

This repository is an archived copy kept so the game can still be played. Pengeby and all of its art, sound and code belong to Danske Bank.

## How to run it

The game is a static website in the `src` folder. It has to be served through a local web server, because opening `index.html` straight from disk (`file://`) stops the game from loading its images and sounds.

1. Open a terminal in the `src` folder.
2. Start a local web server, for example:

   ```bash
   # Python 3
   python -m http.server 8000

   # or Node.js
   npx serve -l 8000
   ```

3. Go to <http://localhost:8000> in your browser and press play.

You need an internet connection, because the game loads jQuery, GSAP and pixi-filters from public CDNs.
