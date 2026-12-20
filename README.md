# RESELL SHOP V8

Sito pubblico statico su GitHub Pages. Il catalogo è letto dal backend API su Cloudflare Worker `resell-shop-v8` e dal database D1 condiviso con RESELL AI V8.

## Architettura
- Frontend pubblico: GitHub Pages, repository `smartech700/Resell-Shop`.
- API pubblica: `https://resell-shop-v8.angelosassonia00.workers.dev`.
- Database: Cloudflare D1 `resell-ai-v8-db` (binding `DB`).
- App privata: Cloudflare Worker `resell-ai-v8`. Non pubblicare mai credenziali o dati interni nel sito.

## Pubblicazione
Il repository utilizza GitHub Actions per distribuire il contenuto statico su GitHub Pages. La pubblicazione è stata verificata con esito positivo per la versione iniziale V8.

## Attivazione delle richieste
Per sicurezza il sito mostra il catalogo ma il checkout è disattivato nel frontend (`ORDERS_ENABLED=false`). Anche l'API rifiuta le richieste finché non viene impostata la variabile Worker `PUBLIC_ORDERS_ENABLED=true`.

Prima di abilitarla:
1. Completare `privacy.html` sostituendo tutti i campi tra parentesi con dati reali del titolare.
2. Verificare informativa, base giuridica, tempi di conservazione, fornitori e trasferimenti dati.
3. Verificare contatti, procedure per richieste privacy e gestione ordini.
4. Abilitare `PUBLIC_ORDERS_ENABLED=true` nelle Variables del Worker `resell-shop-v8` e distribuire.
5. Cambiare `ORDERS_ENABLED` a `true` in `index.html` e pubblicare.
6. Testare una richiesta con un articolo di prova e controllare che il prodotto diventi `reserved` una sola volta.

L'endpoint ordini ricava sempre il prezzo dal database, non dal browser; aggiorna lo stato del prodotto in modo condizionale prima di registrare l'ordine per ridurre il rischio di prenotazioni duplicate. Se la scrittura dell'ordine fallisce, tenta di ripristinare lo stato del prodotto.

## Attenzione
- Il sito non gestisce pagamenti online: l'invio è una richiesta di contatto/prenotazione.
- Non sono configurati dominio personalizzato, gateway pagamenti, analytics o storage immagini dedicato.
- Le immagini devono essere URL HTTPS pubblici finché non verrà configurato uno storage.
- Non inserire mai costi, margini, fornitori, note CRM o credenziali nei dati pubblici.
