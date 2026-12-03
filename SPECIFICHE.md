# AniPixelEngine — Specifiche

Bozza 0.1 · 3 dicembre 2026

> Documento di lavoro: raccoglie le decisioni prese durante il brainstorming e una prima proposta per il linguaggio. Le voci segnate come **Proposto** o **Provvisorio** sono ancora da confermare.

---

## 1. Obiettivo

Un engine che parte da uno spritesheet in pixel art e, grazie a un linguaggio con la sintassi di Rust, produce animazioni pronte da esportare: GIF da condividere, oppure spritesheet + JSON per i motori di gioco.

Si usa in tre modi, tutti costruiti sullo stesso core:

- **dal browser**: sito ospitato su Vercel, nessuna installazione;
- **da terminale**: CLI `anipixel`, funziona offline;
- **come app desktop**: offline, con accesso diretto ai file locali.

Ha una documentazione completa che spiega ogni costrutto del linguaggio nel dettaglio.

---

## 2. Decisioni

| # | Decisione | Stato |
|---|---|---|
| D1 | L'input è uno spritesheet che contiene già più frame | Deciso |
| D2 | Il formato di scambio è PNG + JSON in stile Aseprite (in import e in export) | Deciso |
| D3 | Il core è scritto in Rust | Deciso |
| D4 | Tre distribuzioni dallo stesso core: CLI, web (WASM su Vercel), desktop (Tauri) | Deciso |
| D5 | Il linguaggio è un sottoinsieme di Rust: ogni script valido è anche codice Rust valido | Proposto |
| D6 | Il parser usa il crate `syn` | Proposto |
| D7 | La documentazione è un sito Astro Starlight su Vercel | Proposto |
| D8 | Nome del linguaggio: AniPixel. Estensione dei file: `.apx` | Provvisorio |

---

## 3. Formati di input

### 3.1 PNG + griglia (input minimo)

Un PNG diviso in celle tutte della stessa misura. Va bene con qualsiasi programma di disegno.

- Le celle si numerano da 0, da sinistra a destra e dall'alto in basso.
- Parametri obbligatori: larghezza e altezza della cella, in pixel.
- Parametri opzionali: `margin` (bordo esterno da saltare) e `spacing` (spazio tra una cella e l'altra).
- Una cella completamente trasparente conta comunque come frame: in v1 non c'è rimozione automatica.

### 3.2 PNG + JSON Aseprite (input completo)

Il JSON che Aseprite produce con *File → Export Sprite Sheet*.

- Si accettano entrambe le varianti del campo `frames`: *Array* e *Hash*.
- Campi letti: `frames[].frame` (rettangolo nel PNG), `frames[].duration` (ms), `meta.image`, `meta.size`, `meta.frameTags` (`name`, `from`, `to`, `direction`). `meta.slices` viene letto ma usato solo nelle versioni future.
- Valori di `direction` supportati: `forward`, `reverse`, `pingpong`. Altri valori generano un avviso e vengono trattati come `forward` finché non saranno supportati.
- `rotated: true` → errore chiaro (non supportato in v1). `trimmed: true` → supportato, usando `spriteSourceSize` e `sourceSize`.
- Il formato non ha una specifica ufficiale: il progetto ne mantiene una propria (struct `serde` + test su export reali), che diventa anche una pagina della doc.

### 3.3 File `.aseprite` (futuro)

Il formato binario di Aseprite ha una specifica ufficiale. L'import diretto si potrà fare con crate esistenti come `asefile` o `aseprite-io`. Non è previsto in v1.

---

## 4. Architettura

### 4.1 Struttura del repository

```
anipixel/
├── Cargo.toml              # workspace Cargo
├── crates/
│   ├── anipixel-core/      # modello dati, timeline, rendering, export
│   ├── anipixel-lang/      # parsing (syn), validazione, interprete, registro dell'API
│   ├── anipixel-cli/       # eseguibile `anipixel`
│   └── anipixel-wasm/      # collegamento con il browser (wasm-bindgen)
├── apps/
│   ├── web/                # interfaccia in TypeScript: editor, anteprima, export
│   └── desktop/            # Tauri, riusa l'interfaccia di apps/web
├── docs/                   # sito della documentazione (Starlight)
└── examples/               # sprite e script di esempio, usati anche nei test
```

### 4.2 Pipeline

```
script .apx
    │  syn::parse_file
    ▼
AST Rust ──► validazione (solo costrutti supportati) ──► interprete
                                                            │
                                                            ▼
                                               Project (modello dati)
                                                            │
                                                            ▼
                                     Timeline: frame risolti + durate in ms
                                                            │
                                                            ▼
                                 Renderer: un buffer RGBA per ogni passo
                                                            │
                        ┌──────────────────┬────────────────┴───────────┐
                        ▼                  ▼                            ▼
                       GIF      PNG sheet + JSON Aseprite      Anteprima (web/desktop)
```

### 4.3 Dipendenze principali (Rust)

| Crate | A cosa serve |
|---|---|
| `syn` (feature `full`) | parsing della sintassi Rust; funziona anche fuori dalle macro e in WASM |
| `proc-macro2` (feature `span-locations`) | riga e colonna degli errori quando si usa `syn` fuori da una macro |
| `image` / `png` | lettura e scrittura dei PNG |
| `gif` | export GIF |
| `serde`, `serde_json` | lettura e scrittura del JSON Aseprite |
| `clap` | argomenti della CLI |
| `ariadne` | errori leggibili nel terminale |
| `wasm-bindgen` | collegamento tra il core e JavaScript |

### 4.4 Frontend e strumenti

- **Web**: TypeScript + Vite; editor CodeMirror 6 con evidenziazione Rust (`@codemirror/lang-rust`); anteprima su `<canvas>` con lo smoothing disattivato.
- **Desktop**: Tauri 2. Carica la stessa interfaccia web e chiama il core Rust direttamente, senza passare dal WASM.
- **Doc**: Astro Starlight.

### 4.5 Build e rilascio

- **GitHub Actions** esegue i test, compila il WASM, costruisce sito e doc e li pubblica su Vercel già compilati (così Vercel non deve installare Rust a ogni deploy).
- **A ogni tag di versione**: binari della CLI e installer Tauri per Windows, macOS e Linux su GitHub Releases.
- **Da verificare**: Vercel deve servire il file `.wasm` con il MIME type `application/wasm`.
- **Firma digitale**: senza firma, macOS e Windows mostrano un avviso quando si apre l'app desktop.

---

## 5. Il linguaggio

### 5.1 Principi

1. **È Rust.** Ogni script valido è codice Rust sintatticamente valido. L'API è progettata perché lo stesso codice possa anche compilare davvero contro un crate `anipixel` (vedi 5.10). Nessuna parola chiave inventata.
2. **Dichiarativo.** Uno script descrive le animazioni come valori. Non scrive file, non accede alla rete, non ha effetti collaterali.
3. **Pixel interi.** Coordinate e spostamenti sono sempre numeri interi: non esistono posizioni a metà pixel.
4. **Errori chiari.** Ogni errore ha un codice, una posizione (riga e colonna) e una pagina nella doc.
5. **Una sola fonte di verità.** Ogni funzione dell'API è descritta in un registro nel crate `anipixel-lang`: nome, firma, parametri, default, descrizione. Da quel registro derivano il controllo dei tipi, l'autocompletamento dell'editor e le pagine di riferimento della doc, che quindi non possono andare fuori sincrono.

### 5.2 Esempio completo

```rust
use anipixel::prelude::*;

/// Spritesheet dell'eroe: celle 16×16.
pub fn sheet() -> Sheet {
    Sheet::grid("eroe.png", 16, 16)
}

/// Camminata: frame 0–3 a 8 fotogrammi al secondo, in loop.
pub fn walk() -> Anim {
    Anim::frames(0..4).fps(8).looping()
}

/// La stessa camminata, specchiata verso sinistra.
pub fn walk_left() -> Anim {
    walk().flip_x()
}

/// Respiro: il frame 0 si alza di un pixel.
pub fn idle() -> Anim {
    Anim::seq([frame(0).ms(400), frame(0).offset(0, -1).ms(250)]).looping()
}

/// Colpo subito: due lampi bianchi, poi torna a idle.
pub fn hurt() -> Anim {
    Anim::seq([
        frame(6).flash(Color::WHITE),
        frame(6),
        frame(6).flash(Color::WHITE),
        frame(6),
    ])
    .fps(12)
    .then(idle())
}

/// Attacco: segnala al motore di gioco il frame che colpisce.
pub fn attack() -> Anim {
    Anim::seq([
        frame(8),
        frame(9),
        frame(10).event("hit"),
        frame(11).ms(200),
    ])
    .fps(10)
}

/// Variante rossa della camminata.
pub fn walk_red() -> Anim {
    walk().swap(Color::hex("#3b5dc9"), Color::hex("#b13e53"))
}
```

Regole che si vedono in questo esempio:

- `pub fn sheet() -> Sheet` dichiara lo spritesheet. Ce n'è esattamente uno per file.
- Ogni `pub fn nome() -> Anim` è un'animazione esportata, che prende il nome della funzione.
- Le funzioni senza `pub` sono di supporto: si possono richiamare, ma non vengono esportate.
- I commenti `///` diventano la descrizione dell'animazione, visibile nell'editor e salvata nell'export.

### 5.3 Spritesheet

| Firma | Cosa fa |
|---|---|
| `Sheet::grid(path: &str, w: u32, h: u32) -> Sheet` | PNG diviso in celle `w`×`h` |
| `Sheet::aseprite(path: &str) -> Sheet` | JSON Aseprite; il PNG è quello indicato in `meta.image` |
| `.margin(px: u32) -> Sheet` | bordo esterno da saltare (solo `grid`); default 0 |
| `.spacing(px: u32) -> Sheet` | spazio tra le celle (solo `grid`); default 0 |

I percorsi sono relativi al file `.apx`. Esempio con un JSON Aseprite:

```rust
use anipixel::prelude::*;

pub fn sheet() -> Sheet {
    Sheet::aseprite("eroe.json")
}

/// Prende frame, durate e direzione dal tag "run" di Aseprite.
pub fn run() -> Anim {
    Anim::tag("run").looping()
}
```

Una griglia con bordo e spazi tra le celle si scrive `Sheet::grid("tiles.png", 8, 8).margin(1).spacing(2)`.

### 5.4 Frame

| Firma | Cosa fa |
|---|---|
| `frame(index: u32) -> Frame` | prende un frame per indice |
| `cell(col: u32, row: u32) -> Frame` | prende un frame per colonna e riga (solo `grid`) |
| `.ms(ms: u32)` | durata in millisecondi |
| `.offset(x: i32, y: i32)` | sposta il disegno di `x`, `y` pixel (y positivo = verso il basso) |
| `.flip_x()` / `.flip_y()` | specchia in orizzontale / in verticale |
| `.rot90()` / `.rot180()` / `.rot270()` | ruota in senso orario; 90 e 270 solo con celle quadrate |
| `.flash(color: Color)` | colora di `color` tutti i pixel non trasparenti |
| `.swap(from: Color, to: Color)` | sostituisce un colore esatto con un altro |
| `.event(name: &str)` | associa un evento al frame; finisce nel JSON esportato |

Tutti i metodi restituiscono un `Frame`, quindi si possono concatenare. Le operazioni si applicano nell'ordine in cui sono scritte. I pixel spostati fuori dalla cella vengono tagliati.

### 5.5 Animazioni

**Costruttori**

| Firma | Cosa fa |
|---|---|
| `Anim::frames(indices: impl IntoIterator<Item = u32>) -> Anim` | frame per indice: accetta `0..4`, `0..=3` o `[0, 2, 4]` |
| `Anim::seq(frames: impl IntoIterator<Item = Frame>) -> Anim` | sequenza di frame scritti uno per uno |
| `Anim::tag(name: &str) -> Anim` | animazione presa da un tag di Aseprite |

**Metodi** (restituiscono tutti un `Anim`)

| Firma | Cosa fa |
|---|---|
| `.fps(n: u32)` | durata dei frame senza `.ms()`: `1000 / n` ms, arrotondata all'intero |
| `.once()` | una sola volta (default) |
| `.repeat(n: u32)` | `n` volte in tutto |
| `.looping()` | all'infinito |
| `.reverse()` | inverte l'ordine dei frame |
| `.ping_pong()` | avanti e indietro senza ripetere gli estremi: 0 1 2 3 2 1 |
| `.then(next: Anim)` | accoda un'altra animazione |
| `.offset`, `.flip_x`, `.flip_y`, `.rot90`, `.rot180`, `.rot270`, `.flash`, `.swap` | come per `Frame`, applicati a tutti i frame |

- **Direzione e ripetizione sono indipendenti** e si combinano: `.ping_pong().looping()`.
- **Segmenti.** `.then()` crea un'animazione in più segmenti, ognuno con la sua direzione e ripetizione. I metodi chiamati dopo `.then()` valgono per tutti i segmenti, tranne direzione e ripetizione, che riguardano solo l'ultimo.
- Se un segmento in loop non è l'ultimo, i segmenti successivi non verrebbero mai riprodotti: avviso `APX-W002`.

### 5.6 Durate e valori di default

- Senza `.ms()` né `.fps()`, ogni frame dura 100 ms (10 fps).
- `.ms()` sul frame ha sempre la precedenza su `.fps()` dell'animazione.
- Le durate lette da un JSON Aseprite contano come `.ms()` espliciti.
- Ripetizione di default: una volta. Direzione di default: in avanti.

### 5.7 Colori

| Forma | Esempio |
|---|---|
| `Color::rgb(r, g, b)` | `Color::rgb(255, 0, 68)` |
| `Color::rgba(r, g, b, a)` | `Color::rgba(0, 0, 0, 128)` |
| `Color::hex(s)` | `Color::hex("#ff0044")`, `Color::hex("#ff004480")` |
| costanti | `Color::WHITE`, `Color::BLACK`, `Color::TRANSPARENT` |

`swap` confronta i colori in modo esatto, alpha compreso.

### 5.8 Sottoinsieme di Rust supportato

Il linguaggio cresce per livelli. Al livello 1 basta per tutti gli esempi qui sopra.

| Costrutto | Livello |
|---|---|
| `use anipixel::prelude::*;` | 1 |
| `pub fn nome() -> Sheet` / `-> Anim`, senza parametri | 1 |
| commenti `//`, `/* */`, `///` | 1 |
| letterali interi e stringhe, `true` / `false` | 1 |
| range `a..b`, `a..=b`, array `[a, b, c]` | 1 |
| chiamate di funzione, funzioni associate (`Anim::seq`), metodi, costanti (`Color::WHITE`) | 1 |
| `let` | 1 |
| `fn` con parametri tipizzati (`u32`, `i32`, `&str`, `Color`, `Frame`, `Anim`) | 2 |
| `let mut`, `for … in`, `if` / `else` | 2 |
| aritmetica `+ - * / %`, confronti, `&&`, `\|\|`, `!` | 2 |
| `const NOME: Tipo = valore;` | 2 |
| `Vec::new()`, `.push()`, `vec![…]` | 2 |
| closure, `.map()`, `.collect()`, `match` | 3 |
| `struct`, `enum`, `impl`, trait, generici, lifetime, `mod`, `unsafe`, macro diverse da `vec!` | non previsti |

- Un costrutto non supportato produce un errore `APX-E2xx` che nomina il costrutto e, se è previsto, il livello in cui arriverà.
- Dal livello 2 l'interprete ha un limite di passi di esecuzione, per evitare che uno script con un ciclo infinito blocchi il browser.

Esempio di livello 2 (da aggiungere allo stesso file dell'esempio 5.2):

```rust
/// Saltello: il frame 0 sale di 3 pixel e ridiscende.
pub fn bounce() -> Anim {
    let mut steps = Vec::new();
    for y in [0, -1, -2, -3, -2, -1] {
        steps.push(frame(0).offset(0, y));
    }
    Anim::seq(steps).fps(12).looping()
}

/// Lampeggia `n` volte sul frame indicato.
fn blink(index: u32, n: u32) -> Anim {
    Anim::seq([frame(index).flash(Color::WHITE), frame(index)])
        .fps(15)
        .repeat(n)
}

/// Colpo forte: tre lampi, poi idle.
pub fn hurt_long() -> Anim {
    blink(6, 3).then(idle())
}
```

### 5.9 Errori

Ogni errore ha: codice, messaggio, posizione (riga e colonna), un'etichetta sul punto esatto e, quando possibile, un suggerimento.

| Gruppo | Esempi |
|---|---|
| `APX-E1xx` sintassi | `;` mancante, parentesi non chiusa (messaggi che arrivano da `syn`) |
| `APX-E2xx` costrutto non supportato | `struct` in uno script, closure al livello 1 |
| `APX-E3xx` tipi e argomenti | `frame("a")`, `offset(1)` con un solo argomento |
| `APX-E4xx` semantica | frame inesistente, tag inesistente, due `sheet()`, nessuna animazione, `rot90` con celle non quadrate |
| `APX-W0xx` avvisi | durata arrotondata nella GIF, segmento in loop non finale, colore di `swap` mai trovato |

Esempio di come appare nel terminale:

```
error[APX-E401]: i frame 12 e 13 non esistono
  ┌─ eroe.apx:9:18
  │
9 │     Anim::frames(10..14).fps(8)
  │                  ^^^^^^ lo spritesheet ha 12 frame (0–11)
  │
  = aiuto: controlla la griglia in `sheet()` oppure riduci il range
```

`anipixel explain APX-E401` mostra la spiegazione completa, come fa `rustc --explain`.

**Limite noto di `syn`:** il parsing si ferma al primo errore di sintassi, quindi l'editor mostra un errore di sintassi alla volta (gli errori semantici invece possono essere tanti insieme). Se diventa un problema, il piano B è un parser con recupero dagli errori (vedi 13).

### 5.10 Modalità nativa (futuro)

Dato che ogni script è Rust valido, basta pubblicare un crate `anipixel` con la stessa API, fatta di tipi Rust veri, per ottenere tre cose:

- un gioco scritto in Rust può includere le animazioni come codice compilato;
- rust-analyzer offre autocompletamento e controllo dei tipi in qualsiasi editor, senza lavoro in più;
- in CI, tutti gli esempi della doc vengono compilati come Rust vero: è la garanzia che il linguaggio non si allontani mai da Rust.

Verifica fatta su questa bozza: con uno stub dell'API (solo tipi e funzioni vuote), tutti gli esempi di questo documento compilano come codice Rust con rustc 1.97, senza errori né avvisi.

### 5.11 Formattazione ed editor

- Essendo Rust, gli script si formattano con `rustfmt`, anche con l'estensione `.apx` (verificato su questa bozza; gli esempi del documento sono già nel formato di `rustfmt`). La CLI può offrire `anipixel fmt` appoggiandosi a questo.
- Nell'editor web: evidenziazione Rust di CodeMirror, più autocompletamento e diagnostica che arrivano dal registro dell'API (5.1, punto 5).

---

## 6. Modello dati (core)

```rust
pub struct Project {
    pub sheet: Sheet,
    pub anims: Vec<Animation>,
}

pub struct Sheet {
    pub image: Image,          // pixel RGBA
    pub frames: Vec<Rect>,     // dalla griglia o dal JSON
    pub tags: Vec<Tag>,        // solo dal JSON Aseprite
}

pub struct Animation {
    pub name: String,
    pub doc: Option<String>,   // dal commento ///
    pub segments: Vec<Segment>,
}

pub struct Segment {
    pub steps: Vec<Step>,
    pub fps: Option<u32>,
    pub direction: Direction,  // Forward, Reverse, PingPong
    pub repeat: Repeat,        // Times(n), Forever
}

pub struct Step {
    pub frame: u32,
    pub duration_ms: Option<u32>, // None = usa fps del segmento o il default
    pub ops: Vec<Op>,
    pub events: Vec<String>,
}

pub enum Op {
    Offset { x: i32, y: i32 },
    FlipX,
    FlipY,
    Rotate(Quarter),
    Flash(Color),
    Swap { from: Color, to: Color },
}
```

La **timeline** è la lista dei passi pronti da riprodurre: direzione e ripetizioni espanse, ogni passo con il suo istante di inizio e la sua durata in ms. Un segmento `Forever` viene espanso per un solo ciclo, con un flag che dice di ripeterlo.

---

## 7. Export

### 7.1 GIF

- Scala solo per multipli interi (`--scale 4`), senza interpolazione.
- Il formato GIF misura le durate in centesimi di secondo: le durate vengono arrotondate a multipli di 10 ms, con avviso `APX-W001`. Durate molto brevi (10 ms o meno) vengono spesso rallentate dai browser: meglio evitarle.
- La trasparenza è a 1 bit: un pixel semitrasparente diventa opaco o trasparente in base a una soglia, con un avviso.
- Massimo 256 colori per frame. Per la pixel art di solito basta; altrimenti errore.
- Ripetizione: `looping` → GIF infinita; `repeat(n)` → `n` volte; più segmenti → esportati in sequenza, e se l'ultimo è in loop va in loop l'intera GIF (con avviso).

### 7.2 PNG sheet + JSON Aseprite

- Le operazioni (offset, flash, swap…) vengono **applicate e salvate nei pixel**: ogni passo diverso diventa un frame nuovo nel PNG.
- Ogni animazione occupa un intervallo continuo di frame, perché i tag di Aseprite funzionano così. I frame con pixel identici condividono lo stesso rettangolo nel PNG, quindi l'immagine resta piccola.
- Ogni animazione diventa un `frameTag` con la `direction` corrispondente.
- Gli eventi vanno in un campo aggiuntivo (per esempio `meta.anipixel.events`), che gli altri programmi ignorano.

### 7.3 Altri formati (futuro)

APNG, WebM (solo nella versione web, registrato dal browser), frame come PNG separati, `.aseprite`.

---

## 8. CLI

```
anipixel build eroe.apx --anim walk --out walk.gif --scale 4
anipixel build eroe.apx --sheet --out dist/      # PNG + JSON con tutte le animazioni
anipixel check eroe.apx                          # controlla solo gli errori
anipixel list eroe.apx                           # elenca le animazioni
anipixel explain APX-E401                        # spiega un errore
```

Codici di uscita: `0` tutto bene, `1` errori nello script, `2` comando usato male.

---

## 9. Interfaccia web e desktop

- Editor a sinistra; anteprima a destra con zoom intero e sfondo a scacchi.
- Elenco delle animazioni (le `pub fn`), play/pausa, avanzamento frame per frame, timeline.
- Errori sottolineati nel codice mentre si scrive.
- PNG e JSON si caricano trascinandoli; nella versione web i file restano nel browser.
- Condivisione: lo script compresso nell'URL. Per sprite piccoli anche l'immagine (da valutare il limite di lunghezza degli URL).
- Desktop: stessa interfaccia, più apertura e salvataggio di file locali e ricarica automatica quando il PNG cambia.

---

## 10. Documentazione

Sito Starlight su Vercel.

**Sezioni**

1. Introduzione e installazione (web, CLI, desktop)
2. Tutorial: dal primo sprite a un set completo di animazioni
3. Riferimento del linguaggio: una pagina per ogni funzione e metodo
4. Sottoinsieme di Rust: cosa è supportato a ogni livello e differenze da Rust
5. Formati di input e output
6. CLI
7. Indice degli errori (una pagina per codice)
8. Ricette: camminata, respiro, lampo di danno, varianti di colore…

**Modello di pagina del riferimento**

- Firma Rust
- Cosa fa, in una frase
- Parametri: tipo, valori ammessi, default
- Comportamento preciso, compresi i casi limite (zero, negativi, fuori dalla cella)
- Esempio modificabile con anteprima dal vivo
- Errori e avvisi possibili
- Come appare nell'export JSON

Le pagine di riferimento si generano dal registro dell'API; tutorial e ricette si scrivono a mano. Gli esempi dal vivo usano lo stesso WASM del sito.

---

## 11. Roadmap

| Fase | Contenuto | Risultato |
|---|---|---|
| 0 | Studio di Rust (Rust Book), workspace, CI | repository pronto |
| 1 | Core: PNG, griglia, modello, timeline, rendering, export GIF | GIF generate da codice Rust di test |
| 2 | Linguaggio livello 1 + CLI (`build`, `check`, `list`, `explain`) | primo strumento usabile offline |
| 3 | JSON Aseprite: import, `Anim::tag`, export sheet + JSON | compatibilità con i motori di gioco |
| 4 | Web: WASM, editor, anteprima, condivisione; doc v1 su Vercel | sito pubblico |
| 5 | Linguaggio livello 2, eventi, operazioni sui colori; doc completa | linguaggio maturo |
| 6 | App desktop con Tauri, rilasci per i tre sistemi | installer |
| Dopo | Livello 3, animazione procedurale per parti (slice), import `.aseprite`, crate nativo, APNG | |

Per i test del rendering: confronto con immagini attese salvate nel repository ("golden file").

---

## 12. Domande aperte

1. **Estensione dei file:** `.apx` (identità chiara, ma va configurata negli editor) oppure `.apx.rs` (evidenziazione e rust-analyzer subito, ma si confonde con il codice Rust normale)?
2. **Più spritesheet nello stesso file:** servono?
3. **Animazioni in più segmenti nel JSON:** un tag per segmento, oppure un'unica animazione già espansa?
4. **Pixel spostati fuori dalla cella:** tagliarli (proposta attuale) o allargare la cella in automatico?
5. **`.fps()` dopo `Anim::tag()`:** deve sovrascrivere le durate che arrivano da Aseprite?
6. **Lingua della doc:** solo italiano o anche inglese?
7. **Licenza:** per esempio MIT/Apache-2.0, come gran parte dell'ecosistema Rust?
8. **Layer:** supportarli (per esempio dai file `.aseprite`) o restare su un'immagine piatta?

---

## 13. Alternative valutate

- **Rune.** Linguaggio di scripting per Rust con sintassi molto simile (struct, enum, pattern matching); ha un modulo per WASM e strumenti per language server e generazione della doc. Scartato per ora: è dinamico, quindi i suoi script non sono Rust valido, e si impara meno Rust.
- **Rhai.** Scripting per Rust che gira anche in WASM e si può ridurre a un DSL disattivando parole chiave. Scartato: la sintassi è un misto tra JavaScript e Rust.
- **Parser scritto con chumsky.** Grammatica nostra, con recupero dagli errori e messaggi migliori. Resta il piano B se gli errori di `syn` non bastano.
- **Rust vero, compilato.** Nel browser servirebbe un server che compila ogni script. Rimane come modalità nativa (5.10).

---

## 14. Riferimenti

- Specifica del formato `.aseprite`: https://github.com/aseprite/aseprite/blob/main/docs/ase-file-specs.md
- Phaser, animazioni da JSON Aseprite: https://newdocs.phaser.io/docs/3.55.1/focus/Phaser.Animations.AnimationManager-createFromAseprite
- syn: https://docs.rs/syn
- proc-macro2: https://docs.rs/proc-macro2
- chumsky: https://docs.rs/chumsky
- Rune: https://github.com/rune-rs/rune
- Rhai: https://github.com/rhaiscript/rhai
- Tauri 2: https://v2.tauri.app
- eframe / egui: https://docs.rs/eframe
- asefile: https://docs.rs/asefile
- aseprite-io: https://github.com/spebern/aseprite-io
- Vercel e WebAssembly: https://vercel.com/docs/functions/runtimes/wasm
- The Rust Programming Language: https://doc.rust-lang.org/book/
- Starlight: https://starlight.astro.build
- CodeMirror: https://codemirror.net
