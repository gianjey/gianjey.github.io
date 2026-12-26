# gianjey.github.io

Sorgenti del sito personale di Gianluca Moroni, sviluppatore .NET e C# freelance a Saronno (VA).

Il sito pubblicato è **[www.gianjey.it](https://www.gianjey.it/)**: questo repository ne contiene una copia allineata alla versione online del 24 dicembre 2026.

[![Anteprima del sito www.gianjey.it](docs/anteprima.png)](https://www.gianjey.it/)

## Contenuto

| Percorso | Cosa contiene |
| --- | --- |
| `index.html` | La pagina del sito: HTML, CSS e JavaScript sono tutti in questo file |
| `404.html` | Pagina mostrata per gli indirizzi inesistenti |
| `assets/fonts/` | Font JetBrains Mono (latin e latin-ext) in formato WOFF2 |
| `assets/img/` | Foto del profilo, favicon e immagine per le anteprime sui social |
| `robots.txt`, `sitemap.xml` | Indicazioni per i motori di ricerca |
| `.well-known/security.txt` | Contatto per le segnalazioni di sicurezza |
| `docs/anteprima.png` | Lo screenshot mostrato qui sopra |

Il file `.nojekyll` serve a GitHub Pages per pubblicare anche la cartella `.well-known`.

## Cosa non c'è

La configurazione del server Apache (`.htaccess`) non è nel repository: le intestazioni di sicurezza, i reindirizzamenti e le regole di cache valgono solo su www.gianjey.it.

## Vedere il sito in locale

Il sito è statico, basta servire la cartella:

```
python -m http.server 8000
```

e aprire `localhost:8000` nel browser.
