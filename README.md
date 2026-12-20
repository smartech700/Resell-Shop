# RESELL SHOP V8

Sito pubblico statico su GitHub Pages. Il catalogo è letto dal backend API su Cloudflare Worker `resell-shop-v8` e dal database D1 condiviso con RESELL AI V8.2.

## Architettura
- Frontend pubblico: GitHub Pages, repository `smartech700/Resell-Shop`.
- URL pubblico: https://smartech700.github.io/Resell-Shop/
- API pubblica: https://resell-shop-v8.angelosassonia00.workers.dev.
- Database: Cloudflare D1 `resell-ai-v8-db` (binding `DB`).
- App privata: Cloudflare Worker `resell-ai-v8`. Non pubblicare mai credenziali o dati interni nel sito.
- Motore AI di supporto: Worker `resell-ai-v7-6`.

## Pubblicazione selettiva dei prodotti
La decisione di rendere visibile un capo spetta all'utente dall'app privata RESELL AI V8.2:
1. Ogni capo inserito nel magazzino resta privato per impostazione predefinita.
2. Dalla riga del capo si usa **Rendi pubblico** per inserirlo nel catalogo.
3. Il pulsante diventa **Nascondi shop** per rimuoverlo dal catalogo senza cancellarlo dal magazzino.
4. Le modifiche a un capo già pubblicato vengono sincronizzate automaticamente.
5. Se un capo pubblicato viene eliminato dal magazzino, viene prima rimosso dal catalogo.

Il catalogo pubblico legge esclusivamente i prodotti con `public_visible=1` e stato `available`. L'API pubblica restituisce solo SKU, marca, modello, categoria, taglia, colore, condizione, prezzo, foto e link Vinted. Costi, spese, margini, fornitori, note CRM e dati clienti restano privati.

Per pubblicare servono marca, tipologia e prezzo maggiore di zero. Le foto devono essere URL HTTPS pubblici; le immagini locali non vengono caricate automaticamente perché non è stato attivato uno storage immagini.

## Pubblicazione GitHub Pages
Il repository utilizza GitHub Actions per distribuire il contenuto statico su GitHub Pages.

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
- Non inserire mai costi, margini, fornitori, note CRM o credenziali nei dati pubblici.
