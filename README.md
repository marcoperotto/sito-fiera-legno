# Fiera del Legno di Tavagnasco 2027

Landing page statica, in italiano, dell’edizione 2027. HTML e CSS, senza build, senza backend e senza JavaScript.

Il dominio previsto è `www.fieralegnotavagnasco.it`. DNS, Cloudflare e le impostazioni GitHub non si configurano da questo repository: vanno collegati a parte, quando la pagina sarà pronta da pubblicare.

## Struttura

| Percorso | Ruolo |
| --- | --- |
| `public/index.html` | Landing page |
| `public/404.html` | Pagina per gli indirizzi inesistenti |
| `public/styles.css` | Aspetto (legno, solo CSS) |
| `public/favicon.svg` | Icona SVG |
| `public/fonts/` | Fraunces e Inter, SIL Open Font License, ospitati in locale |
| `wrangler.jsonc` | Asset statici per Cloudflare Workers (`assets.directory`: `./public`) |

Non ci sono dipendenze da installare e non c’è uno script di build.

## Segnaposto

Nome della fiera, edizione 2027 e località (Tavagnasco, Piemonte) sono gli unici dati sulla fiera inseriti. Date, orari, prezzi, indirizzo, espositori, contatti, testi descrittivi, logo, fotografie e mappa **non** sono stati inventati.

Ogni dato mancante è scritto così:

`[DA DEFINIRE: che cosa manca]`

e ha la classe `ph` (fondo giallo, bordo tratteggiato). Per sostituirlo: inserire il testo vero e togliere la classe `ph`. Non pubblicare la pagina finché i segnaposto visibili non sono stati sostituiti o accettati di proposito.

Anche la meta description è un segnaposto. Va aggiornata prima della pubblicazione.

## Cloudflare

Nessun comando di build. La cartella da pubblicare è `public`.

### Cloudflare Pages

- Framework preset: None
- Build command: lasciare vuoto
- Build output directory: `public`
- Root directory: radice del repository

`public/404.html` è la pagina usata per i percorsi sconosciuti.

### Cloudflare Workers (static assets)

`wrangler.jsonc` pubblica già `./public` come sito statico (`assets.directory`, `not_found_handling`: `404-page`). Non serve un passo di build: il deploy usa quella cartella così com’è.

Il blocco `previews` è vuoto di proposito. Workers Builds, sui branch diversi da `main`, esegue `npx wrangler preview`, e quel comando si ferma se il blocco manca. `npx wrangler deploy` (il comando del branch di produzione) non lo richiede. Gli asset non vanno ripetuti dentro `previews`.

## Anteprima in locale

Dalla cartella `public`:

```bash
python3 -m http.server 8765
```

Aprire `http://127.0.0.1:8765/`. I percorsi di CSS, font e icona sono assoluti dalla radice del sito (`/styles.css`, `/fonts/…`, `/favicon.svg`).

## Rispetto alla pagina precedente

Tenuti: italiano, palette legno (corteccia, miele, segatura), motivo degli anelli, font Fraunces e Inter in locale con le licenze OFL, icona SVG a anelli, `theme-color`, pubblicazione statica da `public/` indicata in `wrangler.jsonc`.

Tolti: la data «sabato 28 e domenica 29 agosto 2027» (titolo, meta tag, testo visibile), il conto alla rovescia verso il 28 agosto 2027 alle 9:00 e il JavaScript dei trucioli. Quei dati non risultano forniti. Al loro posto ci sono segnaposto e le sezioni della landing (introduzione, programma, espositori, orari, come arrivare, contatti, galleria).
