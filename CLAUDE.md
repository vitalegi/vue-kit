# vue-kit

Workspace pnpm con il codice condiviso dai frontend Vue di vitalegi (pathfinder-fe, spesucce-fe, mangar-fe e i prossimi).

- **Stack comune e assunzioni**: `docs/frontend-stack.md` in [`vitalegi/platform-3`](https://github.com/vitalegi/platform-3/blob/main/docs/frontend-stack.md) (privato), con stack backend, architettura e convenzioni comuni. Le novità sullo stack frontend (es. accorgimenti emersi migrando un'app) si scrivono lì, non qui.
- **Uso, sviluppo e rilasci**: [`README.md`](README.md).

## Pacchetti

- `packages/api-client` (`@vitalegi/api-client`): TypeScript puro, **nessuna dipendenza da Vue**. Non va aggiunta.
- `packages/auth-cognito` (`@vitalegi/auth-cognito`): `vue`, `pinia` e `vue-router` sono peer dependency, non dipendenze.

Un pezzo di codice entra nel kit solo se serve ad almeno due app. Restano nelle app:

- il codice di dominio;
- i componenti specifici di una singola app;
- le variabili d'ambiente.

<!-- standard:inizio — copia di platform-3/docs/claude-md-standard.md: modificare lì, non qui -->
## Regole comuni

**Richieste**
- Richieste non chiare: **fermarsi e chiedere prima di lavorare**, con una domanda breve e le opzioni, anche se una
  lettura sembra la più probabile. Sui dettagli con una scelta ovvia si procede e si dice quale scelta è stata fatta.
  Le attività automatiche (es. l'aggiornamento delle librerie) non hanno nessuno a cui chiedere: scelgono l'opzione
  più prudente e la segnalano nel riepilogo.

**Git**
- Prima di staccare un branch: `git fetch` e allineare a `origin/main`. Un branch già mergiato non si riusa: si riparte da `main`.
- Prima di aprire una PR: `git fetch` e controllare di essere allineati a `origin/main` (rebase o merge), poi rilanciare i controlli.
- Preferire **un solo argomento per PR**; la PR segue il template del repository. Il merge lo fa il proprietario.
- Messaggi di commit in inglese.

**Test**
- **TDD**: prima il test che fallisce, poi il codice.
- Un test verifica un **effetto** del codice (risposta, stato del database, calcolo, chiamata con parametri calcolati,
  gestione di un errore), con asserzioni sensate; mai solo i dati preparati dal test, mai scritto per alzare la coverage.
  Ogni test ha almeno un'asserzione.
- Mai saltare, disabilitare o mettere in quarantena un test per avere la CI verde: si corregge il test o il codice.
- Prima di ogni commit si eseguono i controlli locali del repository (comandi in questo file).

**Dipendenze, documentazione, segreti**
- Nuove librerie o estensioni: **chiedere prima** (licenza MIT o Apache-2.0, nessuna chiave di licenza).
- La documentazione di una funzionalità va nello stesso commit.
- Mai segreti nei file. Nei repository pubblici nessuna informazione sull'infrastruttura (host, domini, ID, percorsi).
- Date in UTC; gli orari dati al proprietario sono in Europe/Rome (con CET/CEST).
<!-- standard:fine -->

## Regole specifiche

- **Struttura dei test**: blocchi annidati `describe('given …')` / `describe('when …')` / `it('then …')`, in `src/__tests__/` accanto al codice.
- **Mock**: tipizzati (`vi.fn<typeof fetch>()`), come richiede oxlint.
- **Rilasci**: ogni modifica a un pacchetto da rilasciare include un **changeset** (`pnpm changeset`). Le modifiche incompatibili sono `major` e vanno descritte nel changeset con le istruzioni di migrazione per le app.
- **Controlli**: prima di ogni commit `pnpm check` (formattazione, lint, type-check, test, build).
- **Documentazione**: i README dei pacchetti descrivono API e opzioni, e si aggiornano nello stesso commit della modifica.
- **Lingua**: documentazione e commenti in italiano, messaggi di commit in inglese.

## Note tecniche

- Nei test e nel type-check i pacchetti del workspace si risolvono dai sorgenti (alias in `vitest.config.ts`, `paths` nei `tsconfig.json`). Il build usa `dist/` (`tsconfig.build.json`).
- Output ESM valido anche per Node: gli import relativi nei sorgenti hanno l'estensione `.js` (`moduleResolution: NodeNext`, che dà errore se manca). `pnpm check:dist` importa la `dist` con Node puro e fallisce se un pacchetto non si carica.
- Gli script della root filtrano i pacchetti con `--filter "./packages/*"` (nel `package.json` le virgolette sono precedute da `\`, perché stanno dentro una stringa JSON). Le virgolette doppie servono: senza, la shell espande il glob; gli apici singoli non vanno bene perché `cmd.exe` di Windows (la shell degli script di pnpm) non li riconosce e il filtro non trova nessun pacchetto.
