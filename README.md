# Filousophie

## What can be found here

The sourcecode of the Filousophie website: a plain HTML page and a single stylesheet, no build step and no JavaScript.

## Branches

| Branch | Purpose                                  |
| ------ | ---------------------------------------- |
| `code` | Default branch, where development happens |
| `demo` | Preview of what is about to be released   |
| `live` | What is published                         |

## Site Structure

```
filousophie/
├─ index.html
├─ style.css
└─ README.md
```

`style.css` is the only stylesheet the page loads. It is split into sections, in order:
palette, base, font weight, header, main, card, buttons.

### Theme

The colors are the [Gruvbox](https://github.com/morhetz/gruvbox) palette, defined once as
CSS variables on `:root` with `light-dark(light, dark)`, so the page follows the device
theme (`prefers-color-scheme`) automatically. Use `var(--name)` anywhere instead of a hex
code. `light-dark()` needs Chrome 123+, Firefox 120+ or Safari 17.5+.

### Font

[Fraunces](https://fonts.google.com/specimen/Fraunces) from Google Fonts. Set the weight with
`--wght` rather than `font-weight`: the font's softness axis is derived from it
(`SOFT = wght / 9`).

## Coding conventions

The markup and stylesheet follow [BEM](https://getbem.com/):

- **Block**: a standalone component (`.card`, `.header`, `.buttons`, `.button`)
- **Element**: a part of a block, named `block__element` (`.card__title`)
- **Modifier**: a variant, named `block--modifier` (`.button--primary`)

## Running it locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server
```
