# MyLolloTool — AGENTS.md

Contenitore statico di tool single-file HTML, deploy su GitHub Pages (`.github/workflows/static.yml`, push su `main`).
Nessuna build, nessun bundler. UI in italiano.

## Struttura

- `index.html` — shell: sidebar + `<iframe id="frame">`. Sidebar apre via hash (`#lollotool`, `#appunti`, `#turni`, `#datasales`, `#agenti`, `#antistress`). Nessun framework. `#sidebar-foot{margin-top:auto}` contiene `#changelog-box` + `#theme-box`: Novità resta ancorata al fondo giusto sopra lingua/tema. `#sidebar-logo` 40px tonda in alto a destra (`top:14px;right:14px`), stessa altezza del pulsante menu.
- `SCT Tool.html` — SCT TOOL (Clima RAME/FIBRA/Clima3/TV-BOX/Monitoring). Pattern "store in JS" su paste (non mettere valori enormi nei textarea). Watermark autore + istruzioni agente nel commento iniziale: non rimuoverli. Testata full-bleed: `.header-row` a tutta larghezza viewport (`width:100vw`, `margin:0 calc(50% - 50vw) 12px`, riga blu da bordo a bordo sotto il pulsante menu, sempre a 74px dal top), `.brand{margin-left:52px}` fisso (54px sotto 600px, MAI azzerato: il titolo resta sempre a destra del pulsante via CSS, senza spostamento JS). Griglia a 1 colonna sotto 820px, `body{overflow-x:clip}` anti-scroll orizzontale.
- `Turni Swisscom.html` — turni con `html[data-theme]`. Storage: `turni_v7`, `turni_tema`, `turni_link`, `turni_meta7`. Testata full-bleed come SCT Tool: `header` a tutta larghezza viewport (`width:100vw`, `margin:0 calc(50% - 50vw) 12px`, riga blu da bordo a bordo sotto il pulsante menu), `.brand{margin-left:52px}` fisso (54px mobile, mai azzerato: titolo sempre a destra via CSS, nessuno spostamento JS). `h1` nowrap con ellipsis, `body{overflow-x:clip}`. Header: `min-height:60px` (riga blu a 74px dal top), `flex-wrap:nowrap`, `.sub` con ellipsis, `h1` 20px/`1.25` Inter 800. `header` `padding-bottom:8px`/`margin-bottom:12px`; pulsanti header 40px su pc e mobile (come il pulsante menu), icona-sola `.stato` su mobile per lo spazio).
- `DataSales.html` — DB SQLite via sql.js + Chart.js/jspdf da CDN. Default scuro. Pulsanti Backup/Importa nella pagina Impostazioni (non più nella barra in alto); banner modifiche non salvate rimosso (lo stato backup vive nel menù di sinistra: `backupDirty` via `storage` event + messaggio `mylollotool-backup-done`). Header come le altre pagine ma più largo (1600px): altezza totale fissa 60px con `padding-top:14px` sul wrap sticky (riga blu sempre a 74px), `.app-logo{margin-left:66px}` sempre (niente azzeramento oltre 1060px) così il titolo non finisce sotto il pulsante menu. Su telefono (`≤600px`) l'etichetta ultimo backup è nascosta così i pulsanti ci stanno.
- `agenti.html` — card link agenti, storage `mylollotool-agenti`. Testata full-bleed come SCT Tool (riga blu da bordo a bordo sotto il pulsante menu, `.brand{margin-left:52px}` fisso, mai azzerato). Toggle larghezza card (280px/360px) in toolbar, stato in `mylollotool-agenti-width`. Nessuna dipendenza esterna.
- `appunti.html` — note stile My JW (card masonry, visualizzatore sola lettura + editor contenteditable con toolbar: grassetto/corsivo/sottolineato/elenchi/checkbox/colori/link, autosave). Testata full-bleed come SCT Tool (riga blu da bordo a bordo sotto il pulsante menu, `.brand{margin-left:52px}` fisso, mai azzerato). Due tipi: nota libera e telefono (numero + orari semplici/dettagliati per giorno con più fasce + stato aperto/chiuso, numero con `tel:`). Storage `mylollotool-appunti`, ricerca + filtri tipo, export/import JSON da menu ingranaggio. Nessuna dipendenza esterna.
- `novita.html` — pagina "Novità": storico modifiche funzionali (solo uso essenziale, niente grafica). Testata full-bleed come SCT Tool (riga blu da bordo a bordo sotto il pulsante menu, `.brand{margin-left:52px}` fisso, mai azzerato). Stessa palette agenti, `body.dark`, i18n it/de/fr/en, nessun bottone tema/lingua. Costante `SITE_VERSION` nel `<script>`.
- `antistress.html` — hub raccolta pagine antistress: card da array `PAGES` (titolo/descr i18n), click = visualizzatore integrato con iframe + pulsante Nuova scheda. Per aggiungere una pagina: nuovo file HTML + una riga in `PAGES` (+ icona in `ICONE` se serve). Pagine: `simulazione_fluidi.html`, `respiro.html`. Testata full-bleed come SCT Tool, `body.dark`, i18n it/de/fr/en, nessun bottone tema/lingua. Voce menu visibile di default (dal 26/11/2026; migrazione una-tantum in `loadMenuState` con chiave `mylollotool-menu-antistress-visible` per chi aveva il menu salvato; nuove voci vanno in coda anche per chi ha già un menu salvato).
- `respiro.html` — tela di luce che segue il dito, respiro guidato 4-4-6, suono ambientale generato (nessun file esterno), 4 palette, salvataggio PNG. Controlli in basso che svaniscono da soli. i18n it/de/fr/en (chiave globale `mylollotool-lang`), nessun bottone tema/lingua.
- `simulazione_fluidi.html` — simulazione fluidi WebGL2 fullscreen standalone (prima pagina della raccolta). Pannello comandi riducibile col − e nascondibile del tutto (pulsante Nascondi o tasto H, riapre l'ingranaggio ⚙ in alto a destra; stato salvato). i18n it/de/fr/en (chiave globale `mylollotool-lang`, via `data-tk` + `message`/`storage`). Impostazioni in chiave propria `simulazioneFluidi.impostazioni.v1`, fuori dal backup unificato (non ha prefisso coperto). Nessuna dipendenza tema globale.
- `statistiche.html` — pagina Statistiche integrata (aperta dal pulsante grafico in fondo al menu, hash `#statistiche`, non nel menu voci come `novita`). Testata full-bleed come Novità, `body.dark`, i18n it/de/fr/en + tema via `message`/`storage` con chiavi globali. Legge Umami `analytics.salernohub.net` in modo pubblico: config in cima (`UMAMI_SHARE_SLUG` dallo Share URL, niente chiavi segrete), `GET /api/share/slug` → `websiteId`+token in `sessionStorage`, poi `/stats`, `/pageviews`, `/metrics?type=path` con header `x-umami-share-token`/`x-umami-share-context`. KPI (visitatori/visite/pagine viste/rimbalzo), grafico giornaliero SVG (barre pagine viste + linea visitatori) e barre pagine più usate con label `/#id`; selettore Oggi/7/30 giorni; senza slug mostra guida setup + demo. Nota: `index.html` traccia ogni cambio pagina con `umami.track({url:'/#id'})` così le pagine risultano distinte in Umami.
- `DataSales.html`, `Turni Swisscom.html` — hanno dipendenze CDN: i test offline devono tollerare errori rete.

## Tema + lingua globali (2026-11-12)

Fonte unica in fondo alla sidebar di `index.html` (`#theme-box`, riga `.pref-row`): pulsante tema icona (click = cambia, metodo SCT) + pulsante lingua `IT/DE/FR/EN` (click = ciclo, metodo SCT).

- Chiavi globali: `localStorage['mylollotool-theme']` (`light`|`dark`, default `light`), `localStorage['mylollotool-lang']` (`it|de|fr|en`, default `it`).
- Chiavi storiche sincronizzate da `index.html`: tema (`syncLegacyKeys`: `sct-theme`, `turni_tema`=`white|dark`, `theme`) e lingua (`sct-lang`, legacy SCT Tool).
- Propagazione live: `index.html` → iframe via `postMessage({type:'mylollotool-theme'|'mylollotool-lang', ...})` su click e su `iframe load` (+ retry tema 120ms); backup via `storage` event.
- Nessun reload richiesto: `paintFrameNow()` scrive direttamente nel DOM dell'iframe (stessa origine): `body.dark` (Lollo/agenti), `.light-theme` (DataSales), `dataset.theme` (Turni).
- Sidebar `index.html`: segue il tema via `body[data-mtheme]` (`paintMenuTheme` in `setGlobalTheme` + handler `storage`): light `#E5E7EB`/testo `#1F2937`, dark `#26262E`/testo `#EEEEF0` (più chiaro del dark pagine `#0D0D10`).
- `fixToggleOverlap()` in `index.html`: SOLO ripristino, non sposta più niente. Rimuove eventuali `margin-left`/`width` inline messi da vecchie versioni del fix (il posizionamento è tutto CSS). Chiamato su `load`+400ms e `resize` (debounce 150ms) come pulizia.
- Testate full-bleed (SCT, Turni, Agenti, Appunti, Novità; DataSales già a tutta larghezza con `.app-logo{margin-left:66px}`): riga blu da bordo a bordo viewport sotto il pulsante menu, titolo sempre a destra del pulsante via CSS (52px fissi, 54px mobile, mai azzerati). Nessuno spostamento JS.
- Menu personalizzabile: matita in testata sidebar → modalità modifica: trascina le voci col mouse per riordinare, occhio SVG a destra per mostra/nascondi. Stato in `localStorage['mylollotool-menu']` (ordine + hidden); nuove voci in coda; `loadPage` usa solo voci visibili.
- Backup via `storage` event in entrambe le direzioni (stessa origine, anche altre schede).
- Ritorno: nessuna pagina figlia cambia più tema/lingua da sola (pulsanti rimossi); l'handler `message` in `index.html` resta come backup (broadcast=false per evitare loop).
- Apertura diretta (senza iframe): ogni pagina legge prima la chiave globale, poi fallback storico.

Dettagli per file (palette unica DataSales — dark `#0D0D10/#141417/#1A1A1F`, light `#F3F4F6/#FFFFFF/#F9FAFB`; testo dark `#EEEEF0`, light `#1F2937`; accent `#3B82F6`/`#60A5FA` dark, `#2563EB` light; bordi dark `#2A2A35`, light `#E5E7EB`):

- SCT Tool: `body.dark`. Usa variabile `GLOBAL_KEY`, non stringa letterale (grep cerca `GLOBAL_KEY`). Listener `message` + `applyTheme(t, notifyParent)`. Pulsante tema rimosso (2026-11-12): fonte unica nel menu di `index.html`; JS con guard su `btn` nullo. Pulsante lingua `#langBtn` rimosso: `setLang` esposta come `window.__sctSetLang`, comandata da menu via `message`/`storage` (`mylollotool-lang`); dizionario it/de/fr/en già esistente.
- Turni: `documentElement.dataset.theme` (`white`|`dark`). Helper `readTemaGlobale()` / `setTema(t, notifyParent)`. `white` = light globale. Pulsante `#tema` rimosso (2026-11-12): `setTema` con guard su elemento mancante. i18n it/de/fr/en: dizionario `T` + `GIORNI_L`/`MESI_L`/`NOMI_L`, `applyLang()` (testi statici via `data-t`/`data-th`/`data-t-ph`/`data-t-title` + `paintButtons()` + re-render), listener `message`/`storage`.
- DataSales: `:root.light-theme` (assenza classe = dark). Helper `applyThemeFromGlobal()`. Non chiamare `renderStats()` prima del boot (`chMonthly/chTypes` in TDZ): usare try/catch esistente. Pulsante `#themeToggleBtn` rimosso (2026-11-12): `updateThemeIcon()` no-op, sync solo da `index.html`. i18n it/de/fr/en: dizionario `T` + `MONTHS_L`, `applyLang()` (attributi `data-t*` + re-render parziale). ATTENZIONE: `applyLang` NON deve chiamare `refresh()` (migrate/sync scrivono su DB e settano flag modifiche) ma solo `renderSales/renderProducts/loadGoals/renderStats/renderArchive`. Header CSV tradotto: l'import accetta header in tutte le lingue (`HDR` map).
- agenti: `body.dark` (CSS aggiunto in questo repo). Solo ricezione + lettura iniziale, nessun bottone tema nella pagina. i18n it/de/fr/en: dizionario `T` + `ICONL`, `applyLang()` (attributi `data-t*` + `renderIconPicker()` + re-render), listener `message`/`storage`.
- novita: `body.dark`, solo ricezione + lettura iniziale. i18n it/de/fr/en via `T` + attributi `data-t`, listener `message`/`storage` unificati (tema + lingua).

## Novità + versione sito

- Link discreto `#changelog-link` in `#changelog-box`, sopra `#theme-box` (sotto `#menu-links`): icona campana + `<span id="changelog-txt">` + badge `<span id="site-version">`. Stile discreto: `font-size 12px`, `opacity .72`, hover/active come voci menu. Non fa parte di `DEFAULT_MENU` (non riordinabile/nascondibile).
- `index.html`: costante `SITE_VERSION = '1.01'`, testo badge `siteVersionEl.textContent = 'v' + SITE_VERSION`. `MENU_T.news`/`newsTitle` per i18n. `loadPage('#novita')` carica `novita.html` via `changelogLink.dataset.src`, attiva solo `#changelog-link`, aggiorna `document.title`. Click chiude il menu.
- `novita.html`: costante `SITE_VERSION` propria (stesso valore, usata solo per il badge menu). Voci `.entry` con `<strong>vX.XX</strong><time>gg/mm/aaaa</time>` + `<li>` con `<span class="tag">Pagina</span>`.
- REGOLA OBBLIGATORIA: ogni modifica funzionale importante (uso reale: lingua, tema, menu, import/export, DB, turni, calcoli SCT Tool — mai grafica pura) va annotata in `novita.html` in italiano + traduzioni `T` (de/fr/en), con tag pagina e data. Solo modifiche funzionali, niente restyling. Dentro ogni sezione versione, la voce più recente va in cima alla lista.
- Versione: `+0.01` al massimo UNA volta al giorno, solo se c'è almeno una modifica funzionale importante quel giorno. Anche con più modifiche nello stesso giorno, un solo bump. Aggiornare ENTRAMBE le costanti `SITE_VERSION` (`index.html` + `novita.html`) e aggiungere la voce in `novita.html`. Data formato `gg/mm/aaaa`.

## Test locale

```bash
cd /tmp/opencode/MyLolloTool  # o la cartella clonata
python3 -m http.server 8901 &
# apri http://localhost:8901/index.html
```

Test rapidi senza browser:

```bash
grep -c "mylollotool-theme" index.html DataSales.html agenti.html
grep -c "GLOBAL_KEY\|mylollotool-theme" "SCT Tool.html"
grep -c "mylollotool-lang" index.html DataSales.html agenti.html appunti.html "Turni Swisscom.html"
```

Check sintassi JS (estrarre solo `<script>` senza `src`, dopo `<!DOCTYPE html>` per SCT Tool — il commento iniziale contiene la stringa `<script>` e dà falso errore):

```bash
python3 -c "estrai script e node --check"
```

Con Playwright: naviga su `index.html`, apri sidebar (`#toggle`), clicca `#theme-toggle` / `#lang-btn`, verifica `localStorage` (`mylollotool-theme`, `mylollotool-lang`, `sct-theme`, `turni_tema`, `theme`, `sct-lang`) e classi iframe (`body.dark` / `dataset.theme` / `.light-theme`) + testi tradotti. Screenshot sempre con `scale:"css"`. Errori console attesi non bloccanti: `favicon.ico 404`, immagine esterna `rcp.scsstatic.ch`.

## Convenzioni

- Single-file: niente nuovi file asset salvo necessità; inline CSS/JS.
- Niente `localStorage.clear()` aggressivi: solo chiavi proprie.
- Testi UI in italiano. Pesi file: DataSales ~160KB, Lollo ~110KB — non duplicare librerie.
- Push su `main` = deploy Pages automatico. Verificare `git status` prima del commit; non committare `.playwright-mcp/`, screenshot `*.png`, log server.
- REGOLA OBBLIGATORIA: ogni modifica completata va sempre committata e pushata su `main` subito (niente modifiche solo locali).
