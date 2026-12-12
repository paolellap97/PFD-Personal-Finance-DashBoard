# Memo spese: versione indipendente da Claude

Questa è un'app web installabile sul telefono. Si collega direttamente al tuo foglio Google, senza passare da Claude. Fa le stesse cose della versione in Claude: inserimenti, recap e KPI, PAC, elimina movimento, nascondi importi.

Serve un po' di configurazione una volta sola (circa 20 minuti, meglio dal computer). Ti servono un account Google, un account GitHub gratuito e il telefono Android con Chrome.

## File da pubblicare

Sono 7 file, tutti nella stessa cartella: `index.html`, `chart.umd.js`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.

## 1. Crea l'accesso a Google (Google Cloud)

I nomi dei menu possono cambiare un po': cerca le voci equivalenti.

1. Vai su <https://console.cloud.google.com> con lo stesso account Google che possiede il foglio.
2. In alto crea un nuovo progetto, per esempio "Memo spese".
3. Menu "API e servizi" > "Libreria": cerca **Google Sheets API** e premi **Abilita**.
4. Menu "API e servizi" > "Schermata consenso OAuth" (oggi chiamata "Google Auth Platform"):
   - Nome app: Memo spese. Email di assistenza: la tua.
   - Pubblico: **Esterno**.
   - **Utenti di prova**: aggiungi il tuo indirizzo Gmail.
   - Accesso ai dati: aggiungi l'ambito `https://www.googleapis.com/auth/spreadsheets`.
5. Menu "Credenziali" (o "Client") > Crea > **ID client OAuth** > tipo **Applicazione web**.
   - In "Origini JavaScript autorizzate" aggiungi `https://TUONOME.github.io` (il tuo nome utente GitHub, senza percorso e senza `/` finale).
   - Salva e copia l'**ID client**: finisce con `.apps.googleusercontent.com`.

## 2. Pubblica i file su GitHub Pages

1. Su <https://github.com> crea un repository pubblico, per esempio `memo-spese`.
2. "Add file" > "Upload files": carica i 7 file (non lo zip) e conferma.
3. "Settings" > "Pages": in "Branch" scegli `main` e cartella `/ (root)`, poi Salva.
4. Dopo uno o due minuti l'app è su `https://TUONOME.github.io/memo-spese/`.

Nei file non ci sono dati personali: l'ID client e il link del foglio li inserisci dall'app e restano solo sul tuo telefono.

## 3. Installa e accedi dal telefono

1. Apri l'indirizzo dell'app in Chrome.
2. Incolla l'**ID client** e il **link del foglio** quando te li chiede, poi premi "Salva e continua".
3. Premi **Accedi con Google**. Alla prima volta Google avvisa che l'app non è verificata: tocca "Avanzate" e poi "Vai a Memo spese". È normale, l'app è tua.
4. Menu ⋮ di Chrome > **Installa app** (o "Aggiungi a schermata Home"). Da quel momento l'icona si apre come un'app a schermo intero.

## Come si usa

- L'accesso a Google dura circa un'ora. Quando scade, un tocco su "Accedi con Google" lo rinnova.
- L'interfaccia si apre anche senza rete, ma i dati vengono letti dal foglio, quindi serve la connessione.
- "Impostazioni" in alto permette di cambiare ID client o foglio.
- Il tasto a forma di occhio in basso nasconde gli importi subito. Per mostrarli di nuovo prova lo sblocco del telefono (impronta o schermo). Se il telefono non lo permette, chiede un PIN che scegli tu.
- I nuovi movimenti hanno ID `APP-AAAAMMGG-NNNNNN`, con la data del movimento e un progressivo che non ripete mai un ID già presente.

## Sicurezza

- L'ambito richiesto permette di leggere e modificare tutti i fogli Google dell'account mentre sei collegato. Il permesso si può revocare da <https://myaccount.google.com/permissions>.
- In modalità "Test" Google può richiederti di nuovo il consenso ogni tanto, per esempio dopo 7 giorni. Se ti dà fastidio puoi passare l'app a "In produzione" dalla schermata consenso: apparirà lo stesso avviso di app non verificata, che superi allo stesso modo.
- Il blocco degli importi è una protezione contro chi guarda lo schermo, non una vera sicurezza.

## Se qualcosa non va

- **Errore "origin_mismatch"**: l'origine inserita al punto 1.5 non coincide con l'indirizzo dell'app. Deve essere solo `https://TUONOME.github.io`.
- **Errore 403 o "accesso negato"**: l'API Sheets non è abilitata, il tuo indirizzo non è tra gli utenti di prova, oppure stai accedendo con un account diverso da quello del foglio.
- **"Accedi con Google" non apre nulla**: consenti i popup per il sito nelle impostazioni di Chrome.
- **Cambio ai file**: dopo ogni aggiornamento dei file, riapri l'app due volte per ottenere la nuova versione.

Questa versione è stata provata solo con un foglio simulato: lettura, scrittura della riga con il nuovo ID e tabelle PAC funzionano nel test, ma l'accesso reale a Google non è stato verificato.
