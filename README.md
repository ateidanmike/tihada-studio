# Tihada Studio

A browser tool for making on-brand Tihada social posts, carousels, product and QR cards, creator spotlights and captions. Everything is drawn on a canvas in Tihada's style (black, white, yellow `#F3B009`, Inter, dotted grid) and exported as PNG, or as a ZIP for carousels.

## Use it

Open `index.html` in a browser, or serve the folder (for example with GitHub Pages). No build step or server is needed.

- **Formats:** Post 1:1, Portrait 4:5, Story 9:16, Wide 16:9, Print A6 (300 dpi).
- **Layouts:** 18 layouts in three groups: Posts, Numbers and Creators.
- **Carousels:** add, reorder and delete slides, show "Swipe" and "2/4" chips, and download every slide as a ZIP.
- **Captions:** template captions for Instagram, TikTok, X, LinkedIn and WhatsApp. The "Write 3 captions with Claude" button only appears when the page runs inside claude.ai.
- **Saved creators:** names, photos, links and quotes are stored in the browser's local storage only.

The numbers in the starter ideas and carousels are examples. Replace them with real figures before posting.

## Files

- `index.html` is the built page.
- `assets/` holds the screenshots the layouts use.
- `src/src.html` is the source. The owl logo paths are written as `__P1__`…`__P5__` placeholders and filled from `src/paths.txt`.
- `src/build.py` builds the page from the source. Run it inside `src/`, then wrap the output in a document shell as `index.html` does.

External scripts: Google Fonts (Inter), `qrcode-generator@1.4.4` from jsDelivr, and `jszip@3.10.1` from cdnjs.
