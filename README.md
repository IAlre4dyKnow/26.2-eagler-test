# Eaglercraft 26.2 split-file launcher

This package reconstructs the supplied standalone HTML build at runtime. The only file a host page needs to include is `library.min.js`; it downloads 11 data-script chunks, joins the original HTML, and replaces the current document with that HTML.

## Repository layout

- `library.min.js` — automatic loader/launcher
- `chunks/part-01.js` … `chunks/part-11.js` — safely encoded slices of the original HTML

## Usage

```html
<script src="https://cdn.jsdelivr.net/gh/IAlre4dyKnow/26.2-eagler-test@main/library.min.js"></script>
```

After committing the entire folder structure to the repository's `main` branch, jsDelivr serves the entry point and its chunks from the same branch. Keep the chunks together with the loader; do not rename them independently.

## Important

- This is a packaging transformation, not a rewrite or optimization of the game. The original HTML is reconstructed byte-for-byte at the text level before the browser parses it.
- The first load downloads the full game payload (about 76.3 MB) plus small JavaScript wrappers.
- Test from a simple HTTPS page. A site's Content Security Policy may block jsDelivr scripts.
- Publish only if you have authorization to redistribute the included game build and bundled assets. This package does not grant a license or change the original rights.
