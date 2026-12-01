---
'@vitalegi/api-client': patch
'@vitalegi/auth-cognito': patch
---

Gli import interni della `dist` hanno l'estensione `.js`: i pacchetti sono ESM valido anche per Node, quindi Vitest
nelle app li carica senza `test.server.deps.inline`. Aggiunta la licenza MIT al pacchetto.
