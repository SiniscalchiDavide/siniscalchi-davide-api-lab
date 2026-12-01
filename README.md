# Fatti sui gatti e Foto astronomica della NASA

Applicazione web sviluppata in **Angular** con **Bootstrap 5** che interroga due API REST esterne tramite `HttpClient` e gestisce lo stato asincrono mediante **Signal**:
* **Pagina Gatti (`/gatti`)**: recupera curiosità casuali sui gatti dall'API `https://catfact.ninja`.
* **Pagina NASA (`/nasa`)**: mostra la foto astronomica del giorno (APOD) dall'API `https://nasa.gov` con possibilità di selezionare la data e gestione degli errori HTTP (`0`, `400`, `403`, `404`, `429`).

---

## Istruzioni per avviare il progetto dopo il clone

I file contenenti la chiave API personale della NASA (`environment.ts` e `environment.development.ts`) sono esclusi dal repository tramite `.gitignore`. Per eseguire l'applicazione in locale seguire questi passaggi:

### 1. Clonare il repository ed entrare nella cartella dell'app
```bash
git clone https://github.com
cd siniscalchi-davide-api-lab/api-lab
```

### 2. Installare le dipendenze
```bash
npm install
```

### 3. Configurare i file di `environment` con la chiave API NASA
1. Generare una chiave gratuita su [api.nasa.gov](https://nasa.gov) (oppure usare temporaneamente `DEMO_KEY`).
2. Copiare il file di esempio `src/environments/environment.example.ts` creando entrambi i file di configurazione richiesti da Angular:
   * **Su Windows (PowerShell)**:
     ```powershell
     Copy-Item src/environments/environment.example.ts src/environments/environment.ts
     Copy-Item src/environments/environment.example.ts src/environments/environment.development.ts
     ```
   * **Su macOS / Linux**:
     ```bash
     cp src/environments/environment.example.ts src/environments/environment.ts
     cp src/environments/environment.example.ts src/environments/environment.development.ts
     ```
3. Aprire entrambi i file appena creati (`environment.ts` e `environment.development.ts`) e sostituire `'DEMO_KEY'` con la propria chiave personale:
   ```typescript
   export const environment = {
     nasaKey: 'LA_TUA_CHIAVE_PERSONALE',
   };
   ```

### 4. Avviare il server di sviluppo
```bash
ng serve
```
Aprire il browser all'indirizzo **`http://localhost:4200/`**.
