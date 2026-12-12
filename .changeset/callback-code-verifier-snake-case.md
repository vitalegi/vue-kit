---
'@vitalegi/auth-cognito': major
---

Il body di `POST /api/auth/callback` ora è `{ code, code_verifier }` (prima `{ code, codeVerifier }`), come richiede il servizio condiviso `auth`.

Migrazione: i backend che gestiscono ancora il callback in proprio (pathfinder, spesucce, mangar) devono leggere `code_verifier`; finché non passano ad `auth`, le loro app restano sulla versione precedente del kit.
