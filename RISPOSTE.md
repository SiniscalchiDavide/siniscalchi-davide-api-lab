# Risposte alle domande

### 1. A che cosa serve `provideHttpClient()` e in quale file si scrive?
`provideHttpClient()` serve a configurare e rendere disponibile il servizio `HttpClient` in tutta l'applicazione Angular, permettendo ai servizi di effettuare richieste HTTP verso server e API esterne. Inoltre, rappresenta il punto centrale in cui collegare eventuali *interceptor* (ad esempio per allegare automaticamente un token di autenticazione alle richieste).
Si scrive nell'array `providers` del file **`src/app/app.config.ts`**.

---

### 2. Perché `getFact()` restituisce un `Observable<CatFact>` e non direttamente un `CatFact`? In quale momento parte davvero la richiesta?
Perché le richieste di rete sono **asincrone**: la risposta dal server non arriva istantaneamente, ma dopo un certo intervallo di tempo. L'`Observable<CatFact>` rappresenta quindi una "promessa" (un flusso futuro) del dato tipizzato come `CatFact` che arriverà.
La richiesta HTTP **non parte** quando viene chiamato `getFact()`, ma solo nel momento in cui il componente chiama **`.subscribe(...)`** sull'`Observable` per mettersi in ascolto della risposta.

---

### 3. Perché `fatto`, `loading` ed `errore` sono signal? Che cosa rischieresti usando proprietà semplici?
Sono **signal** perché rappresentano lo stato dell'interfaccia che cambia nel tempo in modo asincrono (all'avvio della chiamata, all'arrivo dei dati o in caso di errore).
Poiché le versioni moderne di Angular lavorano in modalità **zoneless** e con strategia **`OnPush`**, usando semplici proprietà TypeScript rischieremmo che la risposta HTTP arrivi dal server ma **la pagina HTML non si aggiorni** (restando vuota o bloccata sullo spinner finché l'utente non interagisce con qualcos'altro). I signal invece notificano immediatamente il template solo quando il loro valore cambia.

---

### 4. Descrivi la richiesta a `catfact.ninja` vista nella scheda Network: metodo, stato, `Content-Type`, durata. Che cosa è cambiato in modalità Offline e che cosa significa lo stato `0`?
* **URL**: `https://catfact.ninja`
* **Metodo**: `GET`
* **Stato**: `200 OK`
* **Content-Type**: `application/json` (risposta JSON con i campi `fact` e `length`, insieme agli header `x-ratelimit-limit: 100` e `x-ratelimit-remaining: 97`)
* **Durata (Timing)**: **`1.76 s`** totali (di cui `1.76 s` di attesa risposta dal server e `0.61 ms` per il download effettivo del JSON)
* **In modalità Offline**: La richiesta viene bloccata immediatamente dal browser senza uscire in rete e nella pagina compare l'alert rosso `Impossibile caricare il fatto: Http failure response for https://catfact.ninja: 0 undefined`.
* **Significato dello stato `0`**: Indica che **non è arrivata alcuna risposta HTTP da un server** (connessione assente o richiesta interrotta prima di raggiungere il server, quindi non esiste un codice di stato HTTP reale).

---

### 5. Perché `ng g environments` crea due file? Quale usa `ng serve` e quale `ng build`?
Crea due file per permettere di usare configurazioni o chiavi API diverse tra l'ambiente di sviluppo locale e quello di produzione finale (tramite la regola `fileReplacements` configurata in `angular.json`):
* **`ng serve`** (sviluppo) compila utilizzando **`src/environments/environment.development.ts`**.
* **`ng build`** (produzione) compila utilizzando **`src/environments/environment.ts`**.

---

### 6. Perché i due file di environment sono nel `.gitignore` e `environment.example.ts` no? Che cosa deve fare chi clona il tuo repository per avviare l'app?
* `environment.ts` e `environment.development.ts` sono nel **`.gitignore`** perché contengono la **chiave API personale** (`nasaKey`), che è una credenziale riservata e non deve essere pubblicata su GitHub (dove verrebbe subito individuata e consumata da bot automatici).
* **`environment.example.ts`**, invece, contiene solo il segnaposto `DEMO_KEY` e **viene caricato su GitHub** per documentare la struttura esatta dei campi necessari all'app.
* **Chi clona il repository** deve copiare `environment.example.ts` creando i due file `environment.ts` ed `environment.development.ts` nella cartella `src/environments/` e sostituire `'DEMO_KEY'` con la propria chiave personale generata su `api.nasa.gov`.

---

### 7. Che cosa fa `HttpParams` e perché si scrive `params = params.set(...)` invece di `params.set(...)`?
`HttpParams` costruisce in modo sicuro e strutturato la **query string** dell'URL (es. `?api_key=...&date=...`), occupandosi anche di codificare correttamente eventuali caratteri speciali.
Si scrive `params = params.set(...)` perché **`HttpParams` è un oggetto immutabile**: il metodo `.set()` non modifica l'oggetto originale, ma restituisce una **nuova istanza** aggiornata con il parametro aggiunto. Senza riassegnare il risultato alla variabile `params`, il nuovo parametro (come `date`) andrebbe perso.

---

### 8. Quali codici di stato gestisce la pagina NASA e quale situazione corrisponde a ciascuno?
* **`0`**: Nessuna risposta dal server (rete assente, connessione interrotta o server irraggiungibile).
* **`400` (Bad Request)**: Richiesta non valida, ad esempio una data fuori dall'intervallo consentito dall'API (prima del 16 giugno 1995 o nel futuro).
* **`403` (Forbidden)**: Chiave API mancante, errata o non autorizzata.
* **`404` (Not Found)**: Nessuna foto trovata per la data selezionata (ad esempio perché non ancora pubblicata).
* **`429` (Too Many Requests)**: Superato il limite massimo di richieste orarie consentite per quella chiave API.

---

### 9. Perché a scuola la `DEMO_KEY` si esaurisce molto prima che a casa?
Perché il limite di richieste della `DEMO_KEY` (30 richieste all'ora e 50 al giorno) viene calcolato per **indirizzo IP pubblico**. A casa solo la propria rete utilizza quell'IP, mentre **a scuola tutti i computer dei laboratori escono su Internet con lo stesso indirizzo IP pubblico** dell'istituto: di conseguenza, le richieste di tutti gli studenti vengono sommate insieme e il limite si esaurisce in pochi minuti.

---

### 10. La tua chiave è fuori da GitHub ma visibile nella scheda Network. È un problema? In quali casi sì e come si risolve?
* **Quando non è un problema**: Per un'API gratuita e didattica come quella della NASA (che non dà accesso a dati privati né comporta costi economici diretti), è normale che la chiave sia visibile nelle richieste del browser.
* **Quando diventa un problema grave**: Se la chiave appartiene a un **servizio a pagamento** (es. OpenAI, Google Maps, servizi cloud con carta di credito collegata) oppure dà accesso a **dati sensibili/privati**, chiunque apra la scheda *Network* del browser può copiarla e usarla a spese del proprietario.
* **Come si risolve**: Non si chiama l'API esterna direttamente dal frontend Angular, ma si crea un **server backend intermedio** (ad esempio in Flask/Node) che custodisce la chiave segreta sul server: Angular chiama il proprio backend e il backend inoltra la richiesta all'API esterna allegando la chiave in modo invisibile all'utente.
