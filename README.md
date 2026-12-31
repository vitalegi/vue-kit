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

I pacchetti sono pubblicati su **npmjs.com** (registry predefinito, accesso pubblico): nell'app basta installarli, senza `.npmrc`, token né permessi particolari nella CI né in Dependabot.

```bash
pnpm add @vitalegi/auth-cognito
```

Le versioni fino a `0.1.1` (`api-client`) e `1.0.0` (`auth-cognito`) sono anche su GitHub Packages; le app che le usano di lì passano a npmjs.com rimuovendo il registry `@vitalegi` dal `.npmrc` e rigenerando il lockfile (il lockfile contiene l'indirizzo da cui è stato scaricato il pacchetto).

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
3. Quando quella PR viene unita, la workflow pubblica su npmjs.com le versioni nuove, con un tag git e una GitHub Release per ciascuna.

La pubblicazione usa il **Trusted Publishing** di npm (OIDC, permesso `id-token: write`): nessun token da salvare, e i pacchetti escono con la provenienza (provenance) verificabile. Va attivato una volta per pacchetto su npmjs.com (Settings → Trusted Publisher → GitHub Actions: organizzazione/utente `vitalegi`, repository `vue-kit`, workflow `release.yml`), dopo che il pacchetto esiste. Un pacchetto nuovo si pubblica la prima volta a mano (`pnpm publish --access public --no-git-checks` dalla cartella del pacchetto, con la 2FA; `pnpm` e non `npm`, perché sostituisce `workspace:^` con la versione vera), poi si configura il Trusted Publisher.

Le app fissano la versione e aggiornano quando vogliono.
