# CyberBrain ECM — canale di distribuzione

Repository pubblico usato solo per distribuire l'applicazione. Il codice sorgente sta altrove.

## `app-status.json`

Letto da CyberBrain ECM a ogni avvio.

| campo | effetto |
|---|---|
| `active: false` | l'app mostra `message` e si chiude |
| `minAllowedVersion` | versioni inferiori vengono bloccate con invito ad aggiornare |
| `message` | testo mostrato all'utente (opzionale) |

Se il file non e' raggiungibile (utente offline) l'app parte normalmente.

## Releases

Gli installer NSIS e `latest.yml` vengono pubblicati qui da `npm run release`.
