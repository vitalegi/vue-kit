# @vitalegi/api-client

## 0.1.2

### Patch Changes

- 79584b5: I pacchetti si pubblicano su npmjs.com (accesso pubblico) invece che su GitHub Packages: le app li installano senza
  `.npmrc` né token. Nessun cambiamento nel codice.

## 0.1.1

### Patch Changes

- 395f07f: Gli import interni della `dist` hanno l'estensione `.js`: i pacchetti sono ESM valido anche per Node, quindi Vitest
  nelle app li carica senza `test.server.deps.inline`. Aggiunta la licenza MIT al pacchetto.
