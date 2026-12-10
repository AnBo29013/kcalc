# KCalc

Web app personale per comporre giornate alimentari di sei pasti con gli alimenti della propria dispensa, con il calcolo di calorie e nutrienti. È una sola pagina HTML: tutti i dati restano nel browser e in un file SQLite dell'utente, senza server e senza account.

Versione corrente: **5.2** (10 dicembre 2026) · [Storico delle versioni](STORICO.md)

<img src="icon-512.png" alt="Icona di KCalc: bilancia pesapersone azzurra con i tasti di una calcolatrice" width="96">

## Funzioni

- **Sei pasti al giorno**: colazione, spuntino della mattina, pranzo, spuntino del pomeriggio, cena e spuntino serale, ciascuno con il proprio totale e il grafico a torta dei macronutrienti.
- **Due giornate in parallelo**, generiche e senza date, che puoi salvare con un nome a scelta.
- **Totale della giornata** con ripartizione per pasto e grafico a curve dell'andamento di calorie, carboidrati, proteine e grassi nei pasti; i macronutrienti sono indicati anche in g/kg di peso.
- **Parametri personali e obiettivi**: con sesso, età, altezza e peso KCalc calcola metabolismo basale e IMC. Gli obiettivi di carboidrati, proteine e grassi vengono dallo schema scelto, con limiti facoltativi di proteine e grassi (in grammi o g/kg) che hanno la priorità: i carboidrati si ricalcolano per mantenere le calorie e il risultato compare nella riga Finale; il totale della giornata li confronta con il consumato. Quattro schemi dietetici pronti (Base, Allenamento 2h, 3h, 4h+) impostano gli obiettivi in un tocco, in grammi al giorno, con un fattore applicato alla differenza rispetto allo schema Base (obiettivo = Base + fattore × (schema − Base)), senza modificare gli schemi. Il fattore si può ricavare da un'uscita in bici: media dei rapporti effettivo/obiettivo di durata e potenza media, oppure indicare a mano.
- **Alimenti dalla dispensa o dall'anagrafica**: ricerca unica con suggerimenti raggruppati per alimento, scadenza e unità di consumo, e filtri In uso, Dispensa di appartenenza, Generico e Valori Riferimento.
- **Quantità in grammi o in unità di consumo** (porzione, fetta, tazza…), anche decimali.
- **Gestione della dispensa**:
  - griglia ordinabile con scadenze evidenziate e conteggio delle confezioni (Num, Tot);
  - rimanenza in grammi, che **Aggiorna Dispensa** scala in base a quanto consumato nella giornata;
  - articoli eliminati nella sezione Cancellati, da cui si ripristinano o si cancellano definitivamente.
- **Sincronizzazione con OneDrive**: un solo database su OneDrive, aggiornato da iPhone e dal computer, con avviso se un altro dispositivo ha salvato nel frattempo.
- **Esportazione di un pasto** come tabella da incollare in Excel, Word o Outlook, oppure come file CSV.
- **Smartphone**: impaginazione adatta all'iPhone; si installa sulla schermata Home come app (PWA).

## Contenuto del repository

| File | Contenuto |
| --- | --- |
| `index.html` | L'app completa: HTML, CSS e JavaScript in un solo file |
| `manifest.webmanifest` | Manifest della PWA: nome, colori e icone |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Icone per iPhone, Android e browser |
| `STORICO.md` | Storico delle versioni e delle modifiche |
| `README.md` | Questo file |

## Pubblicazione con GitHub Pages

1. Crea un repository e carica i file elencati sopra nella cartella principale.
2. Vai in **Settings → Pages** e, in **Build and deployment**, scegli **Deploy from a branch**, ramo `main`, cartella `/ (root)`.
3. Dopo uno o due minuti l'app è raggiungibile all'indirizzo `https://<utente>.github.io/<repository>/`.

Per aggiornare l'app sostituisci `index.html` (e `STORICO.md`) con la nuova versione: GitHub Pages ripubblica in automatico. La versione in uso compare in fondo alla pagina.

> **Riservatezza.** Il sito pubblicato da GitHub Pages è raggiungibile da chiunque abbia l'indirizzo, anche se il repository è privato (salvo i piani Enterprise con accesso limitato). Non caricare nel repository il file Excel né il database: i dati personali restano solo sui tuoi dispositivi.

## Installazione su iPhone

1. Apri l'indirizzo di GitHub Pages con **Safari**.
2. Tocca **Condividi → Aggiungi alla schermata Home**.
3. KCalc si apre a schermo intero, con la propria icona.

## Dati di partenza: il file Excel

KCalc legge un file `.xlsx` con due fogli, collegati dal **barcode**. I fogli e le colonne vengono riconosciuti dal nome. Se il riconoscimento non riesce, li abbini a mano; l'abbinamento viene ricordato per le importazioni successive.

**Foglio anagrafica** (nome che contiene "anagrafica", "alimenti" o "prodotti"): una riga per alimento, valori per 100 g.

| Campo | Obbligatorio | Note |
| --- | --- | --- |
| Barcode | sì | Gli alimenti senza barcode vengono comunque caricati |
| Descrizione | sì | |
| Marca, Tipo | | Le marche "Generico" e "Valori Riferimento" hanno un filtro dedicato |
| Energia (kcal), Carboidrati, di cui zuccheri, Proteine, Grassi, di cui saturi, Fibre, Sale | | Per 100 g |
| Unità di vendita | | Per esempio "Confezione 500 g"; un numero da solo vale grammi |
| Unità di consumo, Grammi per unità di consumo | | Per esempio "Porzione", 80 |

**Foglio dispensa** (nome che contiene "dispensa", "magazzino" o "scorte"): una riga per confezione presente in casa.

| Campo | Obbligatorio | Note |
| --- | --- | --- |
| Barcode | sì | Collega la confezione all'anagrafica |
| Data di scadenza | | |
| Unità di consumo sostitutiva, Grammi per unità sostitutiva | | Sostituiscono quelle dell'anagrafica per questa confezione |
| In corso d’uso | | Sì, X, 1, "aperto" o simili = in uso; vuoto = non in uso |
| Dispensa di appartenenza | | Per esempio Frigo, Credenza, Freezer |

## Salvataggio dei dati

- **Sessione automatica**: il lavoro in corso è salvato nel browser (IndexedDB) a ogni modifica e si ritrova alla riapertura.
- **Database su file `KCalc.sqlite`**: contiene anagrafica, dispensa, giornate salvate, parametri personali e preferenze. Lo apri e lo salvi dalla pagina **Anagrafiche**. Puoi tenerlo, per esempio, su OneDrive.
  - Su computer, con Chrome o Edge, **Salva** riscrive direttamente il file aperto e **Salva come** ne crea uno nuovo.
  - Su iPhone, il salvataggio apre il menu Condividi, da cui scegli **Salva in File**.
  - Sugli altri browser il file viene scaricato.

Lo schema del database (versione 11) ha le tabelle `meta`, `profilo`, `pasto`, `alimento`, `dispensa`, `giornata` e `voce`, più viste pronte per le interrogazioni: `v_dispensa`, `v_voce`, `v_totale_pasto` e `v_totale_giornata`. Il file si apre con qualsiasi client SQLite, come DB Browser for SQLite o DBeaver.

## Sincronizzazione con OneDrive

Da GitHub Pages KCalc può leggere e scrivere il database direttamente nel tuo OneDrive personale, nella cartella `App/KCalc` (in inglese `Apps/KCalc`). È il modo per avere un solo `KCalc.sqlite` aggiornato da iPhone, dove il browser non può sovrascrivere un file salvato.

1. Registra l'app una volta in [Microsoft Entra](https://entra.microsoft.com) con il tuo account Microsoft personale: **Registrazioni app → Nuova registrazione**, nome `KCalc`, tipi di account **Solo account Microsoft personali**.
2. Aggiungi l'URI di reindirizzamento di tipo **Applicazione a pagina singola (SPA)** con l'indirizzo esatto del sito, per esempio `https://<utente>.github.io/<repository>/`.
3. In KCalc, pagina **Anagrafiche → OneDrive**, incolla l'**ID applicazione (client)** e premi **Collega OneDrive**. Ripeti l'accesso su ogni dispositivo.

Con OneDrive collegato, **Salva** aggiorna il file su OneDrive. Prima di scrivere KCalc controlla che nessun altro dispositivo abbia salvato dopo l'ultima apertura; in quel caso avvisa e chiede conferma. All'apertura segnala se su OneDrive c'è una versione più recente.

L'accesso usa OAuth 2.0 con PKCE direttamente dal browser, senza server intermedi, e chiede solo il permesso sulla cartella dell'app (`Files.ReadWrite.AppFolder`). I token restano nel browser del dispositivo; **Scollega** li cancella. Microsoft rinnova l'accesso per circa 24 ore: dopo, KCalc ripete l'accesso in automatico, di solito senza chiedere la password.

## Requisiti

- Un browser recente: Safari su iOS, oppure Chrome, Edge o Firefox su computer.
- Connessione a internet all'apertura, per caricare tre librerie da CDN (e per OneDrive, se collegato):

| Libreria | Versione | Uso | Licenza |
| --- | --- | --- | --- |
| [SheetJS](https://sheetjs.com) | 0.18.5 | Lettura del file Excel | Apache 2.0 |
| [sql.js](https://github.com/sql-js/sql.js) | 1.10.3 | SQLite nel browser (WebAssembly) | MIT |
| [JSZip](https://stuk.github.io/jszip/) | 3.10.1 | Database compresso nel salvataggio da claude.ai | MIT o GPLv3 |

## Note

I valori nutrizionali vengono dal file dell'utente e hanno solo scopo informativo: KCalc non è uno strumento medico né dietetico.
