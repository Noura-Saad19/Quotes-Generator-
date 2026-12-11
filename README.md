# Quotes-Generator-

**Live:** https://noura-saad19.github.io/Quotes-Generator-/

A page that shows a random quote with its author, and a New Quote button that draws another one.

**Stack:** HTML, CSS, Bootstrap 5.0.2, Font Awesome Free 5.15.3, vanilla JavaScript. No build step and nothing to install.

**What it does:**
- `#btnClick` is the New Quote button; every press picks one entry of `quotesArray` at random.
- The quote goes into `#quoteText` and the author into `#quoteAuthor`.
- The nine quotes live in `JavaScript/main.js`. To add one, add `{ author: "...", quote: "..." }` to the array.
- Nothing is fetched at runtime, so the list is the file itself.

**Files:**

```
index.html                    the page: heading, button, the two lines the script fills
css/all.min.css               Font Awesome icons
css/bootstrap.css             Bootstrap 5
css/style.css                 the site's own styles
JavaScript/main.js            the quotes array and the click handler
JavaScript/bootstrap.min.js   Bootstrap
JavaScript/popper.min.js      Popper, needed by Bootstrap
webfonts/                     the icon font files the stylesheet points at
```

**Run it locally:**
1. `git clone https://github.com/Noura-Saad19/Quotes-Generator-.git`
2. `cd Quotes-Generator-`
3. Start a static server: `python3 -m http.server 8000` (on Windows use `py -m http.server 8000`).
4. Open http://localhost:8000 in the browser.
5. Stop the server with Ctrl+C when you are done.

Note the case: the stylesheet folder is `css` in lowercase and the script folder is `JavaScript` with capitals, and the page asks for each with exactly that spelling. Double-clicking `index.html` opens the page too; use the server if the icons come up as empty boxes, because some browsers refuse to load font files from a `file://` page.
