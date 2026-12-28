# KCalc

Web app personale per comporre giornate alimentari di sei pasti con gli alimenti della propria dispensa, con il calcolo di calorie e nutrienti. È una sola pagina HTML: tutti i dati restano nel browser e in un file SQLite dell'utente, senza server e senza account.

Versione corrente: **12.1.7** (28 dicembre 2026) · [Storico delle versioni](STORICO.md)

Numerazione MAGGIORE.MINORE.PATCH: patch per correzioni senza modifiche al database né nuovi box o sezioni; minore per nuovi box o sezioni senza modifiche al database; maggiore per modifiche al database o riorganizzazione dell'interfaccia.

<img src="icon-512.png" alt="Icona di KCalc: bilancia pesapersone azzurra con i tasti di una calcolatrice" width="96">

## Funzioni

- **Sei pasti al giorno**: colazione, spuntino della mattina, pranzo, spuntino del pomeriggio, cena e spuntino serale, ciascuno con il proprio totale e il grafico a torta dei macronutrienti.
- **Allenamento**: scheda propria accanto alle due giornate, organizzata come una giornata con due pasti, Pre-In e Post, composti con gli alimenti della dispensa; il totale di ciascuno si aggiunge ai pasti delle giornate come alimento dalla ricerca ("Allenamento Pre-In", "Allenamento Post"); in testata si inseriscono durata e potenza media dell'allenamento e il riepilogo riporta i carboidrati del Pre-In in g/h, con la nota del calcolo. La **struttura dell'allenamento schedulato** si scrive a blocchi (durata e intensità in frazione decimale dell'FTP, %, W o zone, con ripetizioni) oppure si ricava da un **file .FIT** (allenamento strutturato o attività registrata): durata e potenza media che ne derivano sono un suggerimento, da riportare nei parametri con un tocco.
- **Due giornate in parallelo**, generiche e senza date, che puoi salvare con un nome a scelta.
- **Totale della giornata** in fondo alla pagina, comprimibile anche con Espandi/Comprimi tutti, compatto: i box degli obiettivi riportano la differenza con il segno, lo scostamento % e le unità per kg; zuccheri, saturi, fibre e sale in tabella; ripartizione per pasto e grafico a tutta larghezza con le curve di calorie e macronutrienti e, dietro, le barre della quota % delle kcal di ciascun pasto.
- **Dati fisici e Obiettivi Nutrizionali** (scheda Allenamento ed Obiettivi, in due box separati e comprimibili, come il box Allenamento): con sesso, età, altezza e peso KCalc calcola metabolismo basale e IMC; con l'FTP mostra i W/kg. Gli obiettivi di carboidrati, proteine e grassi vengono dallo schema scelto, con limiti facoltativi di proteine e grassi (in grammi o g/kg) che hanno la priorità: i carboidrati si ricalcolano per mantenere le calorie e il risultato compare nella riga Finale; il totale della giornata li confronta con il consumato. Quattro schemi dietetici pronti (Base, Allenamento 2h, 3h, 4h+) impostano gli obiettivi in un tocco, in grammi al giorno, con un fattore applicato alla differenza rispetto allo schema Base (obiettivo = Base + fattore × (schema − Base)), senza modificare gli schemi. Il fattore correttivo allenamento è la media dei rapporti effettivo/obiettivo di durata e potenza media, con l'effettivo preso dal box Allenamento; si può anche indicare a mano.
- **Alimenti dalla dispensa, dagli integratori o dall'anagrafica**: ricerca unica con suggerimenti raggruppati per alimento, scadenza e unità di consumo, e filtri In uso, Dispensa di appartenenza, Generico e Valori Riferimento; pulsanti di scelta rapida per Polline, Olio EVO, Generici (filtri Anagrafica + Generico), Verdura, Frutta e Carne e Pesce.
- **Quantità in grammi o in unità di consumo** (porzione, fetta, tazza…), anche decimali.
- **Gestione della dispensa**:
  - griglia ordinabile, raggruppata per alimento, scadenza e dispensa, con scadenze evidenziate, giorni alla scadenza e numero di confezioni (Num) modificabile;
  - dispensa di appartenenza scelta dall'elenco delle **Anagrafiche di Base**, dove si gestiscono anche i **Tipi alimento** usati dall'Anagrafica alimenti;
  - filtri per tipo alimento (elenco) e per dispensa di appartenenza (scelta multipla);
  - **Caricamento massivo** da elenco (codice a barre, scadenza gg/mm/aaaa, UdV, dispensa), adatto al lettore di codici a barre e all’incolla da Excel, con verifica prima del caricamento e aggiunta all’anagrafica dei codici sconosciuti;
  - tabella in sola lettura: i dati di ogni riga (scadenza, UdV, in uso, rimanenza, grammi per UdC, dispensa) si cambiano con **Modifica**;
  - **Stampa inventario** in PDF con due colonne vuote per riportare UdV e rimanenza verificate;
  - rimanenza in grammi, che **Aggiorna Dispensa** scala in base a quanto consumato nella giornata;
  - articoli eliminati nella sezione Cancellati, da cui si ripristinano o si cancellano definitivamente.
  - le voci dei pasti che usano un articolo eliminato restano in rosso, con DELETED e quantità 0.
  - filtro Rimanenza 0 per le confezioni finite e pulsante Pulisci filtri;
  - aggiunta manuale di confezioni con codice a barre, scadenza, numero di unità di vendita e, se serve, unità di consumo e dispensa di appartenenza;
  - pulsante **Anagrafica** su ogni riga per aprire l’alimento nell’Anagrafica alimenti.
- **Anagrafica alimenti**: box in Anagrafiche per consultare, aggiungere, modificare ed eliminare gli alimenti (valori per 100 g, unità di vendita e di consumo, marca e linea prodotto con relazione 1:N); le modifiche valgono anche per dispensa, integratori e pasti; pulsante **Togli testo tra parentesi** per ripulire le descrizioni.
- **Dispensa Integratori**: sezione propria in Anagrafiche, con la stessa griglia, gli stessi filtri e le stesse azioni della dispensa, nella ricerca è una fonte a parte.
- **Nome degli alimenti** mostrato come «Descrizione (Marca-Linea prodotto)», o «Descrizione (Marca)» senza linea, con la marca in Proper Case.
- **Aggiungi alimenti ai pasti**: scelto un alimento, la **rimanenza** in dispensa compare in sola lettura subito sotto.
- **Copia negli appunti** dell'intera giornata (testo per i messaggi e tabelle per Word, Excel, Outlook), con lo stesso flag "con Allenamento" del report.
- **Report PDF** della giornata della scheda aperta: totale e obiettivi, ripartizione per pasto, pasti con gli alimenti e, con il flag "con Allenamento" (attivo di default), l'allenamento. La libreria jsPDF si carica da cdnjs solo quando crei il report.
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

> **Riservatezza.** Il sito pubblicato da GitHub Pages è raggiungibile da chiunque abbia l'indirizzo, anche se il repository è privato (salvo i piani Enterprise con accesso limitato). Non caricare nel repository i file Excel né il database: i dati personali restano solo sui tuoi dispositivi.

## Installazione su iPhone

1. Apri l'indirizzo di GitHub Pages con **Safari**.
2. Tocca **Condividi → Aggiungi alla schermata Home**.
3. KCalc si apre a schermo intero, con la propria icona.

## Anagrafica alimenti in Excel

Nella pagina **Dati**, box **File Excel Alimenti**:

- **Esporta Excel** scarica tutta l'anagrafica alimenti in un `.xlsx` (foglio «Anagrafica»), con il codice a barre come testo e il filtro automatico.
- Con l'opzione **con verifica Marca e Linea** il file ha anche «Marca estratta» dopo Marca, «Linea estratta» dopo Linea prodotto e, in fondo, «Corrisponde Marca» e «Corrisponde Linea» (VERO/FALSO). Il testo dell'ultima coppia di parentesi della descrizione è letto come MARCA-LINEA PRODOTTO (divisione sulla prima « - », altrimenti sul primo trattino) e confrontato con i campi, senza distinguere maiuscole, accenti e spazi; senza parentesi le celle restano vuote.
- **Carica Excel** legge il foglio di anagrafica e riconosce le colonne dalle intestazioni (le colonne di verifica sono ignorate). **Azzera l’anagrafica alimenti** e la sostituisce con gli alimenti del file (colonne assenti = campi vuoti), dopo un riepilogo da confermare: nuovi, con dati diversi, uguali e alimenti che escono, con le confezioni e le voci dei pasti che li usano. Gli alimenti del file abbinati per codice a barre (o descrizione + marca) mantengono i collegamenti e passano i nuovi dati alle confezioni; per quelli che escono le confezioni restano con i dati attuali e le voci dei pasti diventano copie fisse. Annulla nella barra.

| Colonna | Note |
| --- | --- |
| Barcode | Chiave dell'alimento; senza barcode vale descrizione + marca |
| Descrizione | Obbligatoria |
| Marca, Linea prodotto, Tipo | La linea prodotto vale solo con una marca |
| Energia (kcal / 100 g), Carboidrati, di cui zuccheri, Proteine, Grassi, di cui saturi, Fibre, Sale | Per 100 g; energia mancante calcolata dai macronutrienti |
| Unità di vendita | Per esempio "500 g"; un numero da solo vale grammi |
| Unità di consumo, Grammi per unità di consumo | Per esempio "Porzione", 80 |

Dispensa e integratori non si importano da Excel: si gestiscono nelle Anagrafiche (aggiunta singola e caricamento massivo) e si conservano nel database.

## Salvataggio dei dati

- **Sessione automatica**: il lavoro in corso è salvato nel browser (IndexedDB) a ogni modifica e si ritrova alla riapertura.
- **Database su file `KCalc.sqlite`**: contiene anagrafica, dispensa, giornate salvate, parametri personali e preferenze. Lo apri e lo salvi dalla pagina **Dati**. Puoi tenerlo, per esempio, su OneDrive.
  - Su computer, con Chrome o Edge, **Salva** riscrive direttamente il file aperto e **Salva come** ne crea uno nuovo.
  - Su iPhone, il salvataggio apre il menu Condividi, da cui scegli **Salva in File**.
  - Sugli altri browser il file viene scaricato.

Lo schema del database (versione 21) ha le tabelle `meta`, `profilo`, `pasto`, `marca`, `linea_prodotto`, `tipo_alimento`, `alimento`, `luogo` (le dispense), `dispensa`, `giornata` e `voce`, più viste pronte per le interrogazioni: `v_dispensa`, `v_voce`, `v_totale_pasto` e `v_totale_giornata`. Il file si apre con qualsiasi client SQLite, come DB Browser for SQLite o DBeaver.

## Sincronizzazione con OneDrive

Da GitHub Pages KCalc può leggere e scrivere il database direttamente nel tuo OneDrive personale, nella cartella `App/KCalc` (in inglese `Apps/KCalc`). È il modo per avere un solo `KCalc.sqlite` aggiornato da iPhone, dove il browser non può sovrascrivere un file salvato.

1. Registra l'app una volta in [Microsoft Entra](https://entra.microsoft.com) con il tuo account Microsoft personale: **Registrazioni app → Nuova registrazione**, nome `KCalc`, tipi di account **Solo account Microsoft personali**.
2. Aggiungi l'URI di reindirizzamento di tipo **Applicazione a pagina singola (SPA)** con l'indirizzo esatto del sito, per esempio `https://<utente>.github.io/<repository>/`.
3. In KCalc, pagina **Dati → OneDrive**, incolla l'**ID applicazione (client)** e premi **Collega OneDrive**. Ripeti l'accesso su ogni dispositivo.

Con OneDrive collegato, **Salva** aggiorna il file su OneDrive. Prima di scrivere KCalc controlla che nessun altro dispositivo abbia salvato dopo l'ultima apertura; in quel caso avvisa e chiede conferma. All'apertura, e ogni volta che torni sull'app, la testata segnala se su OneDrive c'è una versione più recente; mostra anche la sorgente dei dati e l'ora dell'ultimo caricamento.

L'accesso usa OAuth 2.0 con PKCE direttamente dal browser, senza server intermedi, e chiede solo il permesso sulla cartella dell'app (`Files.ReadWrite.AppFolder`). I token restano nel browser del dispositivo; **Scollega** li cancella. Microsoft rinnova l'accesso per circa 24 ore: dopo, KCalc ripete l'accesso in automatico, di solito senza chiedere la password.

## Requisiti

- Un browser recente: Safari su iOS, oppure Chrome, Edge o Firefox su computer.
- Connessione a internet all'apertura, per caricare tre librerie da CDN (e per OneDrive, se collegato):

| Libreria | Versione | Uso | Licenza |
| --- | --- | --- | --- |
| [SheetJS](https://sheetjs.com) | 0.18.5 | Esportazione e caricamento Excel dell’anagrafica | Apache 2.0 |
| [sql.js](https://github.com/sql-js/sql.js) | 1.10.3 | SQLite nel browser (WebAssembly) | MIT |
| [JSZip](https://stuk.github.io/jszip/) | 3.10.1 | Database compresso nel salvataggio da claude.ai | MIT o GPLv3 |

## Note

I valori nutrizionali vengono dal file dell'utente e hanno solo scopo informativo: KCalc non è uno strumento medico né dietetico.
