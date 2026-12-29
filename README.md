# gianjey.github.io

**English** | [Italiano](README.it.md)

Source of the personal site of Gianluca Moroni, freelance .NET and C# developer in Saronno (VA), Italy.

The published site is **[www.gianjey.it](https://www.gianjey.it/)**: this repository holds a copy aligned with the online version of 24 December 2026.

[![Preview of the site www.gianjey.it](docs/anteprima.png)](https://www.gianjey.it/)

## The site

It is a single static page, in Italian, with no build step and no framework: markup, styles and scripts are all inside `index.html`. The look is that of a terminal: dark background and the JetBrains Mono font, served from the repository itself.

A bar at the top links the six sections of the page:

| Entry in the bar | Section |
| --- | --- |
| `chi-sono` | Who I am |
| `cosa-faccio` | What I do |
| `stack` | Technologies |
| `log` | Experience and education |
| `lab` | Interests outside work |
| `contatti` | Contacts |

The page also contains:

- the metadata for search engines and for link previews (Open Graph and Twitter Card), and a JSON-LD block with the structured data of the person, the business and the site;
- the iubenda cookie banner, loaded from the iubenda servers;
- Google Analytics 4, which stays blocked until the visitor accepts the "measurement" purpose in the banner.

## Content

| Path | What it contains |
| --- | --- |
| `index.html` | The page of the site: HTML, CSS and JavaScript are all in this file |
| `404.html` | Page shown for addresses that do not exist |
| `assets/fonts/` | JetBrains Mono font (latin and latin-ext) in WOFF2 format |
| `assets/img/` | Profile photo, favicon and image for the previews on social networks |
| `robots.txt`, `sitemap.xml` | Directions for search engines; both refer to `www.gianjey.it` |
| `.well-known/security.txt` | Contact for security reports |
| `docs/anteprima.png` | The screenshot shown above |

The `.nojekyll` file tells GitHub Pages to publish the `.well-known` folder too.

## What is not here

The configuration of the Apache server (`.htaccess`) is not in the repository: the security headers, the redirects and the cache rules apply only on www.gianjey.it.

## Viewing the site locally

The site is static, it is enough to serve the folder:

```
python -m http.server 8000
```

and open `localhost:8000` in the browser.
