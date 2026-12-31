# @vitalegi/auth-cognito

## 1.0.1

### Patch Changes

- 79584b5: I pacchetti si pubblicano su npmjs.com (accesso pubblico) invece che su GitHub Packages: le app li installano senza
  `.npmrc` né token. Nessun cambiamento nel codice.
- Updated dependencies [79584b5]
  - @vitalegi/api-client@0.1.2

## 1.0.0

### Major Changes

- 11f05bc: Il body di `POST /api/auth/callback` ora è `{ code, code_verifier }` (prima `{ code, codeVerifier }`), come richiede il servizio condiviso `auth`.
  
  Migrazione: i backend che gestiscono ancora il callback in proprio (pathfinder, spesucce, mangar) devono leggere `code_verifier`; finché non passano ad `auth`, le loro app restano sulla versione precedente del kit.

## 0.1.1

### Patch Changes

- 395f07f: Gli import interni della `dist` hanno l'estensione `.js`: i pacchetti sono ESM valido anche per Node, quindi Vitest
  nelle app li carica senza `test.server.deps.inline`. Aggiunta la licenza MIT al pacchetto.
- Updated dependencies [395f07f]
  - @vitalegi/api-client@0.1.1
