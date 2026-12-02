# Warhammer Librarium

A Turkish/English reader for your own Horus Heresy PDF books: underlined names in the text open lore cards with wiki artwork, so you can look up characters, legions and places while you read. Everything stays in your browser.

[![Live demo](https://img.shields.io/badge/live%20demo-mrhakan.github.io%2Fwarhammer--librarium-22c55e?style=for-the-badge&logo=githubpages&logoColor=white)](https://mrhakan.github.io/warhammer-librarium/)
![JavaScript](https://img.shields.io/badge/javascript-vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue?style=for-the-badge)](LICENSE)

![Librarium library view with the Garviel Loken lore card](docs/screenshot.webp)

> **Bring your own books.** No book text or PDF is included in this repository or the
> site. The library lists five novels (Horus Rising, False Gods, Galaxy in Flames,
> The Flight of the Eisenstein, Fulgrim) as metadata only; you add your own PDF copies.

## Features

- **Add PDFs** from your computer; they are parsed with Mozilla PDF.js and stored in your browser (IndexedDB)
- Reader with page navigation, text search and an "original PDF" page view
- **124 lore cards** (characters, Primarchs, Legions, places, technology, ships, terms) linked from the book text, with summaries, related entries and wiki source links
- **247 bundled wiki images** with image galleries
- Bookmarks and personal notes, with JSON export and import
- Turkish and English interface, including glossary definitions in both languages
- You can browse the encyclopaedia and artwork without adding any book

## Usage

Open the [live site](https://mrhakan.github.io/warhammer-librarium/), click **Add PDFs** and
choose your copies of the books. Browsers can clear site storage, so keep your original
PDFs and export your notes from time to time.

### Run locally

```bash
git clone https://github.com/MrHakan/warhammer-librarium.git
cd warhammer-librarium
python3 -m http.server 8000
```

Open <http://localhost:8000>. A local server is required because the app loads JSON files and PDF.js modules.

## Project structure

| Path | Purpose |
| --- | --- |
| `index.html`, `app.js`, `style.css` | Reader UI |
| `pages-storage.js` | IndexedDB storage for imported books and notes |
| `i18n.js` | Turkish/English strings |
| `library.json` | Metadata for the five listed novels |
| `catalog.json` | The 124 lore cards |
| `wiki.json` | Prepared wiki excerpts for key entries |
| `media.json`, `assets/` | Bundled artwork and the wiki file page for each image |
| `vendor/pdfjs/` | Mozilla PDF.js (Apache-2.0) |

The static site uses prepared wiki excerpts; it does not crawl the wiki or need any backend or API key.

## Deployment

`.github/workflows/pages.yml` publishes the site to GitHub Pages on every push to `main`.
Before publishing it fails the build if any `.pdf` or `.epub` file, a local `data/` cache or a
`config.json` is present, or if `library.json` contains book content.

## Sources and rights

Independent fan project, not an official Games Workshop product. Warhammer names,
artwork and book covers belong to their respective rights holders. Each bundled image links
to its wiki file page in `media.json`, and wiki excerpts are attributed to the Warhammer
40,000 Wiki under its licence. PDF.js is distributed under the Apache License 2.0
(`vendor/pdfjs/LICENSE`).

## License

The application code is GPL-3.0. See [LICENSE](LICENSE).
