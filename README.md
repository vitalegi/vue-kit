# vue-kit

Codice condiviso dai frontend Vue di vitalegi: pathfinder, spesucce, mangar e i prossimi.
Lo stack comune e le assunzioni generali sono in [`vitalegi/platform-3`, `docs/frontend-stack.md`](https://github.com/vitalegi/platform-3/blob/main/docs/frontend-stack.md).

## Pacchetti

| Pacchetto                                         | Cosa contiene                                                                                               |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [`@vitalegi/api-client`](packages/api-client)     | Wrapper su `fetch`: autenticazione, un solo refresh per più 401 contemporanei, sessione scaduta, `ApiError` |
| [`@vitalegi/auth-cognito`](packages/auth-cognito) | Login PKCE sulla Hosted UI di Cognito: store Pinia, guard del router, client API autenticato                |

In programma (vedi [stack frontend](https://github.com/vitalegi/platform-3/blob/main/docs/frontend-stack.md), §5): `@vitalegi/ui-theme`, `@vitalegi/eslint-config`, `@vitalegi/tsconfig`.

## Usare i pacchetti in un'app

I pacchetti sono pubblicati su **GitHub Packages**. Nell'app:

1. Aggiungi all'app un file `.npmrc` versionato con **solo** il registry:

   ```
   @vitalegi:registry=https://npm.pkg.github.com
   ```

   Il token non va nel `.npmrc` del repository: pnpm 12 ignora le credenziali con variabili d'ambiente nei file versionati (`Ignored project-level auth setting`), e yarn 1 si ferma se la variabile non è definita.

2. **Sul PC** metti il token nella configurazione utente, `~/.npmrc` (Windows: `C:\Users\<utente>\.npmrc`):

   ```
   @vitalegi:registry=https://npm.pkg.github.com
   //npm.pkg.github.com/:_authToken=${GITHUB_PACKAGES_TOKEN}
   ```

   e imposta la variabile `GITHUB_PACKAGES_TOKEN` (Windows: `setx GITHUB_PACKAGES_TOKEN "ghp_..."`, poi un nuovo terminale). Serve un token GitHub _classic_ con lo scope `read:packages`: i token fine-grained non funzionano con il registry npm di GitHub Packages. La riga del registry rende `@vitalegi/*` raggiungibile anche fuori dai progetti (es. `pnpm view`).

3. **Nella CI** (GitHub Actions) è `actions/setup-node` a scrivere il token nella configurazione utente:

   ```yaml
   permissions:
     contents: read
     packages: read

   jobs:
     build:
       env:
         NODE_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
       steps:
         - uses: actions/setup-node@v7
           with:
             registry-url: https://npm.pkg.github.com
             scope: '@vitalegi'
   ```

   Il `GITHUB_TOKEN` di un'app legge i pacchetti solo se il repository è stato aggiunto in **Package settings → Manage Actions access** di ciascun pacchetto (ruolo Read).

4. **Dependabot** non può usare il `GITHUB_TOKEN`: serve un registry in `.github/dependabot.yml` con un secret di Dependabot (es. `VITALEGI_PACKAGES_TOKEN`; i nomi non possono iniziare con `GITHUB_`). Esempio in `vitalegi/mangar`.

5. Installa: `pnpm add @vitalegi/auth-cognito`.

La build dell'immagine Docker sul Raspberry usa la `dist/` già compilata sul PC, quindi lì non serve nessun token.

I pacchetti sono ESM, distribuiti come JavaScript compilato con i tipi (`.d.ts`), pensati per app compilate con Vite.

## Sviluppo

Requisiti: Node 22.18+ o 24.12+, pnpm (versione in `packageManager`).

```bash
pnpm install
```

```bash
pnpm check
```

`pnpm check` esegue formattazione, lint (oxlint + ESLint), type-check, test (Vitest) e build. Gli altri comandi:

| Comando          |                                     |
| ---------------- | ----------------------------------- |
| `pnpm test`      | test di tutti i pacchetti           |
| `pnpm build`     | compila `packages/*/dist`           |
| `pnpm format`    | Prettier                            |
| `pnpm changeset` | descrive una modifica da rilasciare |

Per provare una modifica in un'app senza pubblicarla:

```bash
pnpm build
```

```bash
cd ../pathfinder/pathfinder-fe && pnpm link ../../vue-kit/packages/auth-cognito
```

## Rilasci

1. Ogni modifica a un pacchetto da rilasciare include un changeset (`pnpm changeset`: tipo patch/minor/major e una riga di descrizione).
2. Al merge su `main`, la workflow **Release** apre o aggiorna la PR "Version Packages", con versioni e CHANGELOG aggiornati.
3. Quando quella PR viene unita, la workflow pubblica su GitHub Packages le versioni nuove, con un tag git e una GitHub Release per ciascuna.

La pubblicazione usa il `GITHUB_TOKEN` della workflow (permesso `packages: write`): nessun secret da configurare.

Le app fissano la versione e aggiornano quando vogliono.
