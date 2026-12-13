# Effortless EPUBs

Landing page for *Effortless EPUBs*, the working manual for **Lea, the EPUB Anvil** — a compiler that turns plain text and XML into validated EPUB 3.3 books.

Live at [effortless-epubs.top](https://effortless-epubs.top).

This repository contains the public landing page. It does not contain the Lea source code (that lives at [SimStim/Lea](https://github.com/SimStim/Lea)) or the book's production sources. A copy of the current EPUB edition is included at the repository root.

## What is here

- `index.html` — page markup plus the small light/dark theme and copy-button scripts
- `styles.css` — all styling, including light and dark appearances

The page is hand-written HTML and CSS. There is no build step, framework, or package manager. Fonts are loaded from Google Fonts.

## Preview locally

Open `index.html` directly, or serve the folder with PHP's built-in server:

```sh
php -S localhost:8000
```

Then visit <http://localhost:8000>.

## Notes

- The book cover is currently a CSS mock-up. To use the final cover, add one `<img class="book-image">` element; the exact spot is marked in `index.html`.
- Book prices, licensing terms, and retailer links are provisional and marked as such on the page.

## Elsewhere

- [Lea on GitHub](https://github.com/SimStim/Lea)
- [Logophilia](https://logophilia.eu)
- Contact: [originals@logophilia.eu](mailto:originals@logophilia.eu)
