# Fiera del Legno di Tavagnasco 2027

Landing page statica, in italiano, dell’edizione 2027. HTML e CSS, senza build e senza backend. L’unico script è il conto alla rovescia; senza JavaScript restano visibili le date.

Il dominio previsto è `www.fieralegnotavagnasco.it`. DNS, Cloudflare e le impostazioni GitHub non si configurano da questo repository: vanno collegati a parte, quando la pagina sarà pronta da pubblicare.

## Struttura

| Percorso | Ruolo |
| --- | --- |
| `public/index.html` | Landing page con manifesto ufficiale |
| `public/media/` | Manifesto ufficiale e logo tronco (WebP/PNG) |
| `public/logo.svg` | Logo ufficiale (versione vettoriale) |
| `public/tavagnasco/` | Guida a Tavagnasco (collegata dalla landing) |
| `public/tavagnasco/index.html` | Scheda unica: territorio, cosa vedere, sentieri, sport, dormire, mangiare |
| `public/tavagnasco/cosa-fare.html` | Reindirizza a `/tavagnasco/#sentieri` (vecchio URL) |
| `public/tavagnasco/media/` | Foto WebP da VisitaTavagnasco |
| `public/espositori/` | Pagina per gli espositori: organizzazione delle aree |
| `public/espositori/media/` | Foto delle aree espositive, ristoro e parcheggio |
| `public/404.html` | Pagina per gli indirizzi inesistenti |
| `public/styles.css` | Aspetto (legno, solo CSS) |
| `public/favicon.svg` | Icona SVG |
| `public/illustrations/` | Adesivi WebP (boscaiolo, trattore, cippatore, motosega), fondo trasparente |
| `public/fonts/` | Fraunces e Inter, SIL Open Font License, ospitati in locale |
| `wrangler.jsonc` | Asset statici per Cloudflare Workers (`assets.directory`: `./public`) |

Non ci sono dipendenze da installare e non c’è uno script di build.

## Contenuto

La landing mostra il manifesto ufficiale, il nome della fiera, lo slogan «Il valore di un territorio in ogni venatura», le date (28–29 agosto 2027), il conto alla rovescia e i collegamenti a espositori e guida al paese.

Il conto alla rovescia parte dal 28 agosto 2027 alle 09:00, ora di Roma. Quell’orario non è mostrato come orario di apertura. Dalle 09:00 del 28 fino alla fine del 29 agosto (ora di Roma) il testo diventa «La fiera è in corso.» Dal 30 agosto: «L’edizione 2027 si è conclusa.»

Il marchio in testata è il nome con gli anelli. Non c’è un segnaposto del logo.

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

### Firebase Hosting (alternativa)

Il sito è statico in `public/`. In repo ci sono `firebase.json` e `.firebaserc` (progetto predefinito: `fiera-del-legno`; vedi anche `.firebaserc.example` se serve un altro ambiente).

1. **Account e CLI** (solo se fai deploy da terminale; con Cloud Agent e MCP Firebase non serve il clone in locale):
   ```bash
   npm install -g firebase-tools
   firebase login
   ```
2. **Progetto**: `.firebaserc` punta già a `fiera-del-legno`. Per un altro progetto, modifica quel file o esegui `firebase use --add`.
3. **Anteprima locale**:
   ```bash
   firebase emulators:start --only hosting
   ```
4. **Pubblicazione**:
   ```bash
   firebase deploy --only hosting
   ```
   L’URL sarà tipo `https://<project-id>.web.app` (o il dominio personalizzato se l’hai collegato in Hosting).

`public/404.html` viene usata automaticamente per gli indirizzi inesistenti. Puoi tenere Cloudflare e Firebase in parallelo finché non sposti il DNS su Firebase.

#### Firebase MCP (agente Cursor / Cloud Agent)

Per far usare all’agente gli strumenti Firebase (Hosting, deploy, domini):

1. **Plugin Firebase** (consigliato): Cursor Marketplace → **Firebase** → installa (MCP + skill).  
   Documentazione: [Firebase MCP server](https://firebase.google.com/docs/ai-assistance/mcp-server).

2. **Cloud Agent** (repo solo su GitHub): il file `.cursor/mcp.json` in repo non basta da solo. Apri [il tuo ambiente Cloud Agents](https://cursor.com/dashboard/cloud-agents/environments/e/fe2bef4f-f478-11f1-a83f-1254d1a6b4db) → **Plugins & MCP** → abilita **Firebase** (stesso server `npx firebase-tools@latest mcp`, opzione `--only hosting` se disponibile nel pannello).

3. **Accesso Google**: alla prima richiesta, completa il login con l’account del progetto **fiera-del-legno** (stesso della console Firebase).

4. **Contesto progetto**: in repo ci sono già `firebase.json` e `.firebaserc` (`fiera-del-legno`). Avvia una **nuova** chat agente sul repo dopo aver abilitato MCP.

5. **Deploy in CI** resta separato: il secret GitHub `FIREBASE_SERVICE_ACCOUNT` serve solo alla Action, non all’MCP.

#### Deploy da GitHub Actions (senza PC)

1. Firebase Console → **Impostazioni progetto** → **Account di servizio** → **Genera nuova chiave privata** (JSON).
2. Su GitHub: repo **sito-fiera-legno** → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**  
   Nome: `FIREBASE_SERVICE_ACCOUNT` — incolla tutto il contenuto del file JSON.
3. Su GitHub → **Actions** → **Deploy Firebase Hosting** → **Run workflow** (branch `main`).  
   Oppure: ogni push su `main` che tocca `public/` rilancia il deploy.

URL atteso: `https://fiera-del-legno.web.app` (e `https://fiera-del-legno.firebaseapp.com`).

#### `www` principale e redirect dall’apex

Non si imposta nel repo: in **Firebase Console** → **Hosting** → **Domini personalizzati**.

1. **`www.fieralegnotavagnasco.it`** deve restare **Connesso** (serve il sito).
2. Per **`fieralegnotavagnasco.it`**: se oggi è un dominio che **serve** il sito, rimuovilo e aggiungilo di nuovo scegliendo **Reindirizza** verso `https://www.fieralegnotavagnasco.it` (opzione al primo passo della procedura guidata). I record DNS su Cloudflare (A + TXT) restano quelli già usati per l’apex.
3. Dopo ogni cambio dominio, se l’apex mostra *Site Not Found*, rilancia **Deploy Firebase Hosting** su GitHub (push su `public/` o **Run workflow**).

## Anteprima in locale

Dalla cartella `public`:

```bash
python3 -m http.server 8765
```

Aprire `http://127.0.0.1:8765/`. I percorsi di CSS, font e icona sono assoluti dalla radice del sito (`/styles.css`, `/fonts/…`, `/favicon.svg`).

## Rispetto alle versioni precedenti

Tenuti: italiano, palette legno, anelli, font Fraunces e Inter in locale, icona SVG, pubblicazione da `public/`, date 28 e 29 agosto 2027, conto alla rovescia e trucioli di legno.

La pagina è solo una landing: non ci sono le sezioni programma, espositori, orari, come arrivare, contatti e galleria.

## Pagina Tavagnasco

In `public/tavagnasco/` c’è una pagina unica in italiano sul paese (territorio, storia, cosa vedere, sentieri, sport, dove dormire, dove mangiare). Dalla landing si apre con il bottone «Scopri il Paese» nella barra verde in basso. I testi riassumono fonti pubbliche; itinerari dal [Comune](https://www.comune.tavagnasco.to.it/it-it/vivere-il-comune/itinerari); foto e indirizzi ospitalità/attrazioni da [VisitaTavagnasco](https://www.visitatavagnasco.it/it-it/), con WebP in `public/tavagnasco/media/`.

## Pagina Espositori

In `public/espositori/` c’è la scheda dedicata a chi vuole esporre: area al coperto (2.400&nbsp;m²), area all’aperto (2.000&nbsp;m²), area espositiva–dimostrativa (5.000&nbsp;m²), dimostrazioni in campo, conferenze, punti ristoro e parcheggio. Si apre dalla landing con «Per gli espositori». Le foto sono in `public/espositori/media/`.
