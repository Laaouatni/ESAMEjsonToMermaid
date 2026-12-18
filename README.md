# ESAMEjsonToMermaid

Applicazione web Svelte 5 + SvelteKit usata per organizzare argomenti scolastici
ed esami multidisciplinari in un diagramma Mermaid interattivo.

L'applicazione mantiene in TypeScript le materie, gli argomenti, i nuclei
tematici e i collegamenti tra di essi. Due gruppi di checkbox permettono di
selezionare ciò che appare nel diagramma. Alla modifica dello stato, il codice
genera una stringa `flowchart LR`, la passa alla libreria Mermaid e inserisce
il relativo SVG nella pagina.

Il progetto non importa JSON da un file esterno nel codice attuale: i dati
sono costanti TypeScript e il nome JSON nel titolo indica l'idea originaria
oppure una precedente rappresentazione strutturata, non un'implementazione
basata su upload o API.

## Caratteristiche principali

- Materie scolastiche configurabili.
- Argomenti separati per materia.
- Quattro nuclei tematici trasversali.
- Collegamenti con spiegazioni testuali.
- Generazione dinamica di Mermaid.
- Evidenziazione dei collegamenti per colore tematico.
- Render SVG a schermo.
- Tema Mermaid scuro.
- Interfaccia in Svelte 5.
- Schema dati tipizzato in TypeScript.
- Tailwind CSS v4 integrato tramite plugin Vite.

## screenshot
<img width="1599" height="5428" alt="31218" src="https://github.com/user-attachments/assets/38754893-7e7e-4231-be47-571ddf0f4a04" />


## Tecnologie

- Svelte 5
- SvelteKit 2
- TypeScript
- Vite 6
- Mermaid 11
- Tailwind CSS 4
- `@tailwindcss/vite`
- `adapter-auto`
- pnpm lockfile

Non contiene backend, database, autenticazione o persistenza dei dati.
L'applicazione è interamente lato browser a partire dalle costanti presenti nel
repository.

## Struttura

```text
ESAMEjsonToMermaid/
├── README.md
└── app/
    ├── package.json
    ├── pnpm-lock.yaml
    ├── svelte.config.js
    ├── vite.config.ts
    ├── tsconfig.json
    └── src/
        ├── app.css
        ├── app.d.ts
        ├── app.html
        ├── lib/
        │   ├── constants/
        │   │   ├── listaArgomenti.ts
        │   │   ├── listaCollegamenti.ts
        │   │   └── listaNucleiTematici.ts
        │   └── types/
        │       └── typeConstants.ts
        └── routes/
            ├── +layout.svelte
            └── +page.svelte
```

Il codice applicativo si trova nella directory `app/`. Per eseguirlo è
necessario entrare in quella directory.

## Modello dei dati

### Materie e argomenti

`listaArgomenti.ts` definisce `LISTA_ARGOMENTI`.

Materie presenti:

- Italiano
- Storia
- Matematica
- Inglese
- Meccanica
- Motoria
- Educazione civica

Ogni materia contiene un array readonly di argomenti. Esempi:

| Materia | Argomenti inclusi |
| --- | --- |
| Italiano | Marinetti, Ungaretti, Pascoli, Gabriele D'Annunzio, Verga, Zola, Pirandello, Saba, Futurismo, Svevo, Dorian Gray |
| Storia | Seconda rivoluzione industriale, Fascismo, Crollo di Wall Street, Prima guerra mondiale, Nazismo, Rivoluzione russa |
| Matematica | Curva di Keeling, Curva di Widmark, crescita batterica, somministrazione di farmaci, G96, derivate |
| Inglese | Fonti rinnovabili, risk, metalli ferrosi, manufacturing operations, Coketown, CAD |
| Meccanica | Additive manufacturing, trattamenti termici, gestione della produzione, statistica, placchette, qualità |
| Motoria | Qatar 2022, sicurezza, alimentazione, sistema cardiocircolatorio, tregua di Natale, Olimpiadi 1936 |
| Educazione civica | Agenda 2030, riciclo, RAEE, articoli della Costituzione, donne nella Prima guerra mondiale, sicurezza |

Gli array sono readonly grazie a `as const`. Il nome delle materie diventa il
tipo TypeScript `TypeMaterie`.

### Nuclei tematici

`listaNucleiTematici.ts` contiene i quattro temi trasversali:

- Ambiente e energia
- Salute e sicurezza
- Lavoro, industria e innovazione
- Tempo

La loro unione definisce `TypeNucleiTematici`.

### Collegamenti

`listaCollegamenti.ts` contiene una struttura nidificata:

```text
Nucleo tematico
  -> Materia
    -> Argomento
      -> Array di spiegazioni testuali
```

Esempio concettuale:

```text
AMBIENTE E ENERGIA
  MATEMATICA
    CURVA DI KEELING
      -> spiegazioni sulla relazione tra rivoluzione industriale e CO2
```

Ogni spiegazione è una stringa. Nel diagramma viene usata come etichetta della
freccia tra argomento e nucleo tematico.

### Tipi TypeScript

`typeConstants.ts` deriva i tipi dalle costanti invece di mantenere enumerazioni
indipendenti:

- `TypeMaterie` deriva dalle chiavi di `LISTA_ARGOMENTI`;
- `TypeArgomenti<T>` deriva dagli elementi della materia selezionata;
- `TypeNucleiTematici` deriva dagli elementi di `LISTA_NUCLEI_TEMATICI`;
- `TypeCollegamenti` tipizza la struttura nidificata dei collegamenti.

Le spiegazioni devono essere stringhe.

## Generazione del diagramma

Il codice principale si trova in `app/src/routes/+page.svelte`.

All'avvio:

1. vengono calcolate tutte le materie disponibili;
2. viene creato lo stato reattivo delle materie;
3. viene creato lo stato reattivo dei nuclei tematici;
4. Italiano è selezionato in modo predefinito;
5. Salute e sicurezza e Lavoro, industria e innovazione sono selezionati;
6. Mermaid viene inizializzato con tema dark;
7. il diagramma viene generato e inserito nel DOM.

### Stato delle selezioni

Le variabili reattive sono:

```typescript
let wantedMaterie = $state({});
let wantedNucleiTematici = $state({});
```

Le checkbox modificano i rispettivi valori booleani tramite gli handler
`onchange`.

Svelte 5 richiede che questi oggetti siano inizialmente valorizzati in una
forma coerente con i tipi. Nel sorgente attuale l'inizializzazione usa `{}` e
poi popola le proprietà nei cicli successivi.

### Generazione della stringa Mermaid

`generateMermaidString()` costruisce manualmente una stringa come:

```mermaid
flowchart LR
  subgraph NUCLEI_TEMATICI["NUCLEI TEMATICI"]
    TEMATICA_0["SALUTE E SICUREZZA"]
  end
  subgraph MATERIE["MATERIE"]
    subgraph MATERIA_0["ITALIANO"]
      MATERIA_0__ARGOMENTO_0["UNGARETTI"]
    end
  end
  MATERIA_0__ARGOMENTO_0------>|"testo del collegamento"|TEMATICA_0
```

L'esempio non è necessariamente un'uscita reale completa: mostra la forma
generata dai nodi e dai collegamenti.

Il generatore usa indentazione tabulare attraverso `indentationNumber` e:

1. scrive `flowchart LR`;
2. crea il subgraph dei nuclei tematici;
3. assegna un ID numerico a ciascun nucleo visibile;
4. crea il subgraph delle materie;
5. crea un subgraph per ciascuna materia selezionata;
6. crea un nodo per ogni argomento della materia;
7. scorre i collegamenti disponibili;
8. inserisce ogni freccia con l'etichetta, se presente;
9. genera istruzioni Mermaid per i colori.

### Identificatori

Le chiavi usate nel file sono simili a:

```text
TEMATICA_0
MATERIA_0
MATERIA_0__ARGOMENTO_3
```

Gli argomenti possono avere lo stesso testo in una materia diversa, ma
ricevono ID legati alla materia. Il generatore usa però anche una mappa
`idToGetArgomenti` indicizzata dal solo nome dell'argomento. Un argomento
uguale in due materie potrebbe quindi sovrascrivere l'ID precedente nella
mappa, anche se l'ID del nodo contiene l'indice della materia.

## Rendering

La pagina importa Mermaid in modalità browser:

```typescript
import mermaid from "mermaid";
```

Nella funzione `generateMermaidCollegamenti()`:

1. genera la stringa Mermaid;
2. stampa la stringa in console;
3. chiama `mermaid.render()` con un ID che contiene `Date.now()`;
4. legge `svg`;
5. sostituisce `innerHTML` di `#mainElement`.

Mermaid è inizializzato con:

```typescript
theme: "dark"
startOnLoad: true
```

La pagina crea l'SVG lato browser e lo inserisce nel contenitore principale.

## Colori dei collegamenti

Ogni nucleo tematico ha un colore fissato nel programma:

| Nucleo | Colore |
| --- | --- |
| Ambiente e energia | Verde |
| Salute e sicurezza | Rosso |
| Lavoro, industria e innovazione | Giallo |
| Tempo | Blu |

Il generatore raccoglie gli indici delle frecce per colore e produce istruzioni
`linkStyle`. Gli collegamenti non associati a una classe esplicita usano
default bianco con spessore 5 px.

I nodi dei nuclei tematici ricevono il colore di riempimento corrispondente.
Per il giallo viene impostato anche un colore nero del testo.

## Interfaccia

La pagina mostra due colonne o due gruppi flex:

- Materie;
- Nuclei tematici.

Ogni voce è una checkbox con etichetta.

Sotto i controlli è presente:

```html
<main id="mainElement" class="bg-black"></main>
```

Le checkbox reagiscono modificando oggetti `$state`. Il progetto usa anche
Tailwind utility come `flex`, `justify-around`, `p-2`, `gap-2`, `text-2xl`,
`font-semibold` e `bg-black`.

Il layout non contiene salvataggio su URL, download del diagramma o esportazione.

## Avvio locale

La directory principale contiene soltanto il repository. Il progetto Svelte è
in `app/`.

```bash
cd app
npm install
npm run dev
```

Con pnpm:

```bash
cd app
pnpm install
pnpm dev
```

Vite mostra normalmente l'indirizzo locale come `http://localhost:5173/`.

## Build e preview

```bash
cd app
npm run build
npm run preview
```

La build usa `@sveltejs/adapter-auto`. Sulla piattaforma attuale la build
termina senza una configurazione specifica del deploy, ma `adapter-auto`
richiede una configurazione esplicita se il target non viene rilevato.

Per un deploy statico o provider-specifico è necessario configurare
`@sveltejs/adapter-*` appropriato in `svelte.config.js`.

## Script disponibili

| Comando | Funzione |
| --- | --- |
| `npm run dev` | Avvia il server Vite/SvelteKit |
| `npm run build` | Produce la build |
| `npm run preview` | Avvia la preview della build |
| `npm run check` | Esegue sync e `svelte-check` |
| `npm run check:watch` | Controlla i tipi in modalità watch |
| `npm run prepare` | Sincronizza SvelteKit |

La directory `app/README.md` è il README creato dal template SvelteKit e non
documenta il progetto reale.

## Casi d'uso

L'applicazione è stata costruita per un esame e prepara collegamenti tra:

- materie scolastiche;
- argomenti specifici;
- nuclei tematici trasversali;
- spiegazioni personali;
- percorso discorsivo da usare nella presentazione orale.

Serve come mappa visiva, non come sistema che calcola automaticamente i
collegamenti dal testo. Le relazioni sono inserite a mano nei file TypeScript.

## Decisioni di progetto

La scelta dei dati in costanti permette di:

- evitare un backend;
- usare il type inference;
- filtrare materie e argomenti;
- vedere la struttura dei collegamenti nel codice;
- rigenerare il Mermaid senza una libreria separata;
- modificare facilmente spiegazioni e collegamenti.

Le spiegazioni non sono separate in entità o oggetti: sono array di stringhe.
Questo semplifica l'applicazione ma rende più difficile aggiungere metadati,
ordini, fonti o categorie oltre al testo.

## Limiti e problemi conosciuti

- La directory sorgente non ha test automatici.
- `listaArgomenti.ts`, `listaNucleiTematici.ts` e `listaCollegamenti.ts`
  contengono dati didattici specifici di un esame e non sono dati generici.
- Le spiegazioni contengono alcuni refusi, abbreviazioni e testo informale.
- Non esiste un'interfaccia per modificare i dati in runtime.
- Non è possibile aggiungere materie o nuclei dinamicamente dall'UI.
- Non c'è upload JSON o import/export.
- Non c'è download PNG, SVG o Markdown.
- Non c'è copiare negli appunti del sorgente Mermaid.
- Non c'è URL persistente dello stato dei filtri.
- Il reload della pagina riporta allo stato iniziale.
- Le selezioni non vengono salvate in localStorage o query parameter.
- Il rendering viene avviato sia da `onMount()` sia da `$effect()`, quindi può
  essere chiamato più volte durante il ciclo reattivo.
- Ogni rigenerazione sostituisce `innerHTML` con una nuova chiamata Mermaid.
- Non esiste una cancellazione o una chiusura di render precedenti.
- La logica stampa in console il sorgente Mermaid.
- Un collegamento con spiegazione vuota viene rappresentato senza etichetta,
  non come nodo separato.
- Le query o le virgolette nelle spiegazioni vengono modificabili in modo
  semplice; il codice sostituisce le virgolette doppie con apostrofi.
- Gli ID delle frecce e dei nodi sono costruiti dall'ordine dei dati. Cambiare
  l'ordine degli array modifica gli ID e il diagramma.
- Un argomento con lo stesso nome in materie diverse può avere collusione nella
  mappa `idToGetArgomenti`, perché la mappa usa il testo dell'argomento come
  chiave.
- `wantedMaterie` e `wantedNucleiTematici` iniziano da `{}` e vengono popolate
  successivamente. È possibile rafforzare i tipi con oggetti inizializzati
  esplicitamente.
- Alcuni tipi readonly sono assegnati ad array mutabili in `+page.svelte`.
- `Object.entries()` restituisce chiavi `string`; alcune vengono castate o
  confrontate con array tipizzati con union letterali.
- `svelte-check` segnala attualmente sei errori TypeScript nel componente
  principale.
- La build Vite/SvelteKit completa correttamente nonostante questi errori
  diagnostici; il check dei tipi va quindi considerato separato dalla build.
- Mermaid aggiunge una quantità importante di JavaScript al bundle; il build
  mostra più chunk sopra soglie consigliate e avvisa sui chunk grandi.
- `svelte.config.js` usa `adapter-auto` e non definisce una destinazione di
  deploy concreta.

I sei errori emersi da `npm run check` riguardano soprattutto l'inizializzazione
vuota degli oggetti reattivi, readonly array, `includes()` con `Object.entries()`
e tipi string invece di union letterali.

## Cronologia Git

La repository contiene 88 commit. La maggior parte dello sviluppo è datata
tra il 3 maggio e il 5 maggio 2025.

I messaggi mostrano:

- inizializzazione del progetto;
- creazione dei dati;
- primi collegamenti;
- configurazione dei nuclei tematici;
- due merge tra branch `dev` e `main`;
- correzione e ampliamento dei collegamenti;
- ultimo aggiornamento del file `listaCollegamenti.ts`.

Molti commit hanno messaggi `save` o `SAVE`. Sono checkpoint di sviluppo, non
commit di release. Le README descrivono il comportamento attuale e non
garantiscono una pubblicazione stabile.

## Possibili miglioramenti

- inizializzare esplicitamente tutte le selezioni;
- correggere i tipi readonly/mutable;
- risolvere gli errori segnalati da `svelte-check`;
- evitare render duplicati da `onMount` ed `$effect`;
- salvare e ripristinare i filtri;
- generare ID indipendenti dal nome degli argomenti;
- aggiungere file JSON import/export;
- aggiungere esportazione SVG/PNG;
- aggiungere un pulsante per copiare il testo Mermaid;
- separare la generazione dalla libreria del browser;
- aggiungere test sui collegamenti e sul generatore;
- aggiungere testi alternativi o accessibilità alle checkbox;
- configurare un adapter SvelteKit specifico;
- ridurre il bundle con importazioni Mermaid specifiche o lazy loading;
- spostare i dati scolastici in file JSON o moduli modulari;
- aggiungere fonti alle spiegazioni;
- supportare modifiche dinamiche dall'interfaccia.
