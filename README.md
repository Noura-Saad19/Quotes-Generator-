# Quotes-Generator-

**Live:** https://noura-saad19.github.io/Quotes-Generator-/

A page that shows a random quote with its author, and a button to draw another one.

The quotes are a fixed array in `JavaScript/main.js`, so the list is edited in the file rather than loaded from anywhere. Every press picks one at random from that array.

**Stack:** HTML, CSS, vanilla JavaScript, Bootstrap 4, Font Awesome 5 (the webfonts are in `webfonts/`).

**Run it locally:**

```bash
cd Quotes-Generator-
python3 -m http.server 8000
```

Then open http://localhost:8000. Nothing is fetched at runtime and there is no build step.
