# Pengeby

*[Read in English](README.md)*

Dette er det originale (OG) **Pengeby**-spil fra **Danske Bank**: browserspillet, hvor børn tjener penge ved at tage jobs rundt i byen og lærer at bruge og spare dem.

Dette repository er en arkiveret kopi, som er gemt, så spillet stadig kan spilles. Pengeby og al grafik, lyd og kode i spillet tilhører Danske Bank.

## Sådan kører du spillet

Spillet er en statisk hjemmeside i mappen `src`. Det skal køres gennem en lokal webserver, for hvis du åbner `index.html` direkte fra disken (`file://`), kan spillet ikke hente sine billeder og lyde.

1. Åbn en terminal i mappen `src`.
2. Start en lokal webserver, for eksempel:

   ```bash
   # Python 3
   python -m http.server 8000

   # eller Node.js
   npx serve -l 8000
   ```

3. Gå til <http://localhost:8000> i din browser, og tryk på spil.

Du skal have internetforbindelse, fordi spillet henter jQuery, GSAP og pixi-filters fra offentlige CDN'er.
