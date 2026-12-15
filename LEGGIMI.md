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

- Senza il passaggio "Restare collegati" qui sotto, l'accesso a Google dura circa un'ora e poi serve un tocco su "Accedi con Google".
- L'interfaccia si apre anche senza rete e mostra l'ultima copia dei dati salvata sul telefono. Per aggiornare i dati dal foglio serve la connessione.
- "Impostazioni" in alto permette di cambiare ID client o foglio.
- Il tasto a forma di occhio in basso nasconde gli importi subito. Per mostrarli di nuovo prova lo sblocco del telefono (impronta o schermo). Se il telefono non lo permette, chiede un PIN che scegli tu.
- I nuovi movimenti hanno ID `APP-AAAAMMGG-NNNNNN`, con la data del movimento e un progressivo che non ripete mai un ID già presente.

## Restare collegati (niente accesso a ogni apertura)

Google rilascia di base accessi di un'ora. Per rimanere collegato serve un accesso permanente, che si ottiene con il segreto del client.

1. In Google Cloud apri il client OAuth creato al punto 1 e copia il **Segreto client** (inizia con `GOCSPX-`).
2. Nell'app apri "Impostazioni", incolla il segreto nel campo apposito e premi "Salva e continua".
3. Premi **Accedi con Google** un'ultima volta. Da lì in poi l'app rinnova l'accesso da sola a ogni apertura.
4. Nella schermata consenso di Google Cloud premi **Pubblica app** (stato "In produzione"). Se resta in modalità Test, Google fa scadere l'accesso permanente dopo 7 giorni e dovrai accedere di nuovo.
5. Se dopo l'accesso compare l'avviso che Google non ha rilasciato l'accesso permanente, vai su <https://myaccount.google.com/permissions>, togli l'accesso a "Memo spese" e accedi di nuovo.

Cosa devi sapere:

- Il segreto e l'accesso permanente restano solo nel browser del tuo telefono. Non vanno mai nel repository GitHub, quindi non incollarli nei file.
- Chi usa il tuo telefono sbloccato può aprire l'app e leggere il foglio. Il tasto a forma di occhio con PIN aiuta solo contro chi sbircia.
- Il pulsante "Esci da Google" nelle Impostazioni cancella l'accesso dal telefono. Puoi anche revocarlo da <https://myaccount.google.com/permissions>.
- Se non vuoi usare il segreto, l'app continua a funzionare come prima, con l'accesso di un'ora.

## Funzioni aggiunte nell'ultima versione

- **Modifica di un movimento**: nella lista, tocca la matita. Il movimento torna nel modulo, cambi quello che serve e premi "Salva modifica". L'ID non cambia.
- **Inserimento offline**: ogni nuovo movimento viene prima salvato sul telefono e poi inviato al foglio. Se sei offline, resta in coda ("in attesa di invio") e parte appena torna la rete. Puoi modificarlo o eliminarlo prima dell'invio, e c'è il pulsante "Invia ora".
- **Spese ricorrenti**: nel modulo, il campo "Ripetizione" crea una ricorrenza settimanale o mensile a partire dalla data scelta. Alla prima ricorrenza l'app crea nel tuo spreadsheet un foglio chiamato **Ricorrenti**.
  - Scelta una ripetizione, compare il campo **Fine ricorrenza**: è l'ultimo giorno in cui la spesa può ripetersi. Se lo lasci vuoto la ricorrenza non ha fine. Dopo quella data non vengono più proposte scadenze e nell'elenco compare "conclusa il …".
  - Se hai già un foglio Ricorrenti, l'app aggiunge da sola la colonna FINE (la 11ª). Le ricorrenze già create restano senza fine.
  - Se una ricorrenza ha più scadenze arretrate, la scheda lo dice e compare "Conferma tutte".
  - Quando una scadenza arriva, compare in alto nella scheda Inserimenti con "Conferma" e "Salta". Conferma crea il movimento nel foglio Spese con la data della scadenza, senza scrivere niente da sola.
  - Dall'elenco "Spese ricorrenti" puoi mettere in pausa, riattivare o eliminare una ricorrenza. Per cambiarne l'importo, eliminala e creane una nuova.
  - Nelle ricorrenze mensili il giorno resta quello scelto: il 31 diventa 28 o 29 a febbraio, poi torna 31.
- **Filtri per periodo**: nel Recap e nella lista dei movimenti c'è un selettore di periodo.
  - Scegli tra Mese, Mese specifico, Anno, Ultimi 30 giorni, Ultimi 90 giorni, Ultimi 12 mesi, Tutto e Intervallo personalizzato (con due date).
  - Le frecce ‹ › spostano il periodo indietro o avanti: un mese, un anno o l'intera finestra scelta. Sotto il selettore leggi le date esatte.
  - Nel Recap ogni voce (entrate, uscite, investimenti, restante) mostra la variazione in percentuale rispetto al periodo precedente. Se il periodo è ancora in corso, il confronto usa lo stesso numero di giorni: il mese in corso si confronta con l'inizio del mese scorso, non con tutto il mese. Per un mese o un anno già conclusi il confronto è con l'intero mese o anno precedente.
  - La scelta viene ricordata sul telefono. Se aggiungi un movimento fuori dal periodo visualizzato, il filtro passa a "Tutto" per mostrartelo.
  - Il filtro "Anno" e "Mese" separati del Recap sono stati sostituiti da questo selettore.
- **Scheda Alert**: confronta ogni etichetta con la media dei 6 mesi precedenti, per il mese in corso e per il mese scorso.
  - Segnala le etichette oltre il 30% sopra la media e almeno 30 euro in più, il totale delle uscite oltre il 20% e almeno 100 euro in più, e le singole spese oltre 50 euro e più di 3 volte il solito per quell'etichetta.
  - "Vedi movimenti" mostra le spese coinvolte, "Ignora" spegne solo quell'avviso, "Silenzia" spegne l'etichetta per sempre. Dalla voce "Ignorati e silenziati" puoi riattivarli.
  - Il numero rosso sulla scheda indica gli alert attivi.

**Dati salvati sul telefono**: per funzionare offline l'app tiene sul telefono una copia dei movimenti, la coda da inviare, gli alert ignorati e il PIN. Il tasto a forma di occhio nasconde gli importi a schermo, ma non protegge questa copia. "Esci da Google" in Impostazioni cancella la copia dei dati, mentre la coda ancora da inviare resta finché non viene spedita.

**Come aggiornare**: sostituisci su GitHub `index.html`, `sw.js` e `privacy.html`, poi apri l'app due volte. Non serve rifare nessuna configurazione.

## Sicurezza

- L'ambito richiesto permette di leggere e modificare tutti i fogli Google dell'account mentre sei collegato. Il permesso si può revocare da <https://myaccount.google.com/permissions>.
- In modalità "Test" Google può richiederti di nuovo il consenso ogni tanto, per esempio dopo 7 giorni. Se ti dà fastidio puoi passare l'app a "In produzione" dalla schermata consenso: apparirà lo stesso avviso di app non verificata, che superi allo stesso modo.
- Il blocco degli importi è una protezione contro chi guarda lo schermo, non una vera sicurezza.

## Se qualcosa non va

- **Errore "origin_mismatch"**: l'origine inserita al punto 1.5 non coincide con l'indirizzo dell'app. Deve essere solo `https://TUONOME.github.io`.
- **"Google non riconosce l'ID client o il segreto"**: ricontrolla i due valori in Impostazioni.
- **Errore 403 o "accesso negato"**: l'API Sheets non è abilitata, il tuo indirizzo non è tra gli utenti di prova, oppure stai accedendo con un account diverso da quello del foglio.
- **"Accedi con Google" non apre nulla**: consenti i popup per il sito nelle impostazioni di Chrome.
- **Cambio ai file**: dopo ogni aggiornamento dei file, riapri l'app due volte per ottenere la nuova versione.

Questa versione è stata provata solo con un foglio e un servizio Google simulati: lettura, scrittura della riga con il nuovo ID, tabelle PAC e rinnovo automatico dell'accesso funzionano nel test, ma l'accesso reale a Google non è stato verificato.
