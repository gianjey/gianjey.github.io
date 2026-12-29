# gianjey.github.io

[English](README.md) | **Italiano**

Sorgenti del sito personale di Gianluca Moroni, sviluppatore .NET e C# freelance a Saronno (VA).

Il sito pubblicato è **[www.gianjey.it](https://www.gianjey.it/)**: questo repository ne contiene una copia allineata alla versione online del 24 dicembre 2026.

[![Anteprima del sito www.gianjey.it](docs/anteprima.png)](https://www.gianjey.it/)

## Il sito

È una sola pagina statica, in italiano, senza fase di build e senza framework: markup, stili e script stanno tutti dentro `index.html`. L'aspetto è quello di un terminale: sfondo scuro e font JetBrains Mono, servito dal repository stesso.

Una barra in alto porta alle sei sezioni della pagina:

| Voce della barra | Sezione |
| --- | --- |
| `chi-sono` | Chi sono |
| `cosa-faccio` | Cosa faccio |
| `stack` | Tecnologie |
| `log` | Esperienza e formazione |
| `lab` | Interessi fuori dal lavoro |
| `contatti` | Contatti |

La pagina contiene anche:

- i metadati per i motori di ricerca e per le anteprime dei link (Open Graph e Twitter Card), e un blocco JSON-LD con i dati strutturati della persona, dell'attività e del sito;
- il banner dei cookie di iubenda, caricato dai server di iubenda;
- Google Analytics 4, che resta bloccato finché il visitatore non accetta la finalità "misurazione" nel banner.

## Contenuto

| Percorso | Cosa contiene |
| --- | --- |
| `index.html` | La pagina del sito: HTML, CSS e JavaScript sono tutti in questo file |
| `404.html` | Pagina mostrata per gli indirizzi inesistenti |
| `assets/fonts/` | Font JetBrains Mono (latin e latin-ext) in formato WOFF2 |
| `assets/img/` | Foto del profilo, favicon e immagine per le anteprime sui social |
| `robots.txt`, `sitemap.xml` | Indicazioni per i motori di ricerca; entrambi fanno riferimento a `www.gianjey.it` |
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
