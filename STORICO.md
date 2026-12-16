# KCalc – Storico delle versioni

Aggiornato al 16 dicembre 2026 · versione corrente 10.0.0

KCalc è alla versione 10.0.0 (16 dicembre 2026): 74 versioni numerate in sette giornate di sviluppo, precedute da una fase iniziale non numerata.

KCalc è un'app personale in un solo file HTML per comporre giornate alimentari di 6 pasti dagli alimenti della dispensa e dell'anagrafica, con totali nutrizionali e dati salvati in SQLite. Ogni versione è distribuita in tre forme: artefatto claude.ai, KCalc.html per OneDrive personale e KCalc-web.zip per GitHub Pages. Le tabelle sono in ordine dalla versione più recente; gli orari sono quelli di rilascio, ora di Roma.

## Numerazione delle versioni

Dalla versione successiva alla 7.7 la numerazione ha tre livelli, MAGGIORE.MINORE.PATCH:

- **Patch** (es. 7.7.1): correzioni e modifiche che non toccano il database e non aggiungono sezioni o box.
- **Minore** (es. 7.8.0): nuovi box o sezioni, senza modifiche al database.
- **Maggiore** (es. 8.0.0): modifiche al database (nuovo schema) o riorganizzazione dell'interfaccia.

Le versioni fino alla 7.7 mantengono la numerazione a due livelli con cui sono state rilasciate.

## Versioni 2.7–10.0.0 (8–16 dicembre 2026)

| Versione | Data | Modifiche |
| --- | --- | --- |
| 10.0.0 | 16 dic, 12:50 | **Maggiore** (riorganizzazione dell'interfaccia; database invariato, schema 19). Il **Totale della giornata** si sposta in fondo alla pagina, dopo i pasti e separato dallo Spuntino serale da uno spazio; Espandi tutti / Comprimi tutti agiscono anche sul suo box. In **Target Nutrizionali** i pulsanti Applica passano nella prima colonna della griglia. I box **Dati fisici** e **Allenamento** diventano comprimibili, con un riepilogo su una riga da chiusi (dati fisici: sesso, età, altezza, peso, FTP, metabolismo basale, IMC, W/kg; allenamento: durata, potenza media, CHO Pre-In g/h, blocchi della struttura). |
| 9.0.0 | 16 dic, 12:25 | **Maggiore** (database allo schema 19). **Totale della giornata compatto**: nei box degli obiettivi solo la differenza con il segno (+/−); zuccheri, saturi, fibre e sale in una tabella accanto al box dei Grassi; su iPhone Calorie a tutta larghezza. **Grafico per pasto e tabella dei pasti a tutta larghezza**, con barre verticali affiancate dietro alle linee che mostrano la quota % delle kcal del pasto da carboidrati, proteine e grassi (asse a destra). Tolte le descrizioni sotto le azioni e la didascalia del grafico. **Espandi tutti / Comprimi tutti** sulla riga del titolo dei pasti; agiscono anche sul box Aggiungi alimenti ai pasti. Scheda rinominata **Allenamento ed Obiettivi**. **FTP** nei Dati fisici (W) con il rapporto W/kg (`profilo.ftp_w`). **Struttura dell'allenamento schedulato** nel box Allenamento: blocchi con durata e intensità (frazione dell'FTP in decimali come 0.95 o 0,95, %, W, rampe, zone Z1–Z7, “rec”), ripetizioni anche annidate, commenti con #; riepilogo, errori e tabella dei blocchi; riga nel report PDF (`giornata.struttura_allenamento`). Pulsante **Carica file .FIT**: da un allenamento strutturato ricava i passi, da un'attività registrata i giri con la potenza media; pulsante **Pulisci** per svuotare la struttura. Durata e potenza media ricavate sono **solo un suggerimento**: i parametri per gli obiettivi restano manuali, con il pulsante “Usa come parametri”. **Scelta rapida** nel box di aggiunta: Olio EVO, Verdura (Valori Riferimento) e Polline dall'anagrafica Generico, senza cambiare fonte né filtri. Corretto il formato h:mm che poteva mostrare “1:60”. |
| 8.0.3 | 16 dic, 11:25 | Totale della giornata: calorie, carboidrati, proteine e grassi compaiono solo nei box degli **Obiettivi personali** (quando hanno un obiettivo), non più anche nei riquadri sottostanti, che restano per zuccheri, saturi, fibre e sale. In ogni box, accanto ai valori mancanti, lo **scostamento percentuale** dall'obiettivo e le **unità per kg** di peso (consumato / obiettivo, in g/kg o kcal/kg). Senza obiettivi i riquadri restano come prima. |
| 8.0.2 | 16 dic, 11:05 | Totale della giornata: per carboidrati, proteine e grassi, sotto i grammi e i g/kg, lo **scostamento percentuale dall'obiettivo** finale (consumato − obiettivo, ÷ obiettivo), in verde entro ±5 %, in arancione se sotto, in rosso se sopra; senza obiettivo compare “nessun obiettivo”. Corretto anche lo sbordamento su iPhone del messaggio di conferma dell'aggiunta quando l'alimento ha l'etichetta di scadenza. |
| 8.0.1 | 14 dic, 17:05 | Correzione: i suggerimenti di **marca**, **linea prodotto** e **tipo** nel modulo dell'anagrafica (e della dispensa di appartenenza nel modulo di aggiunta in dispensa) non comparivano su tutti i browser. Sostituiti con un elenco proprio: si apre al tocco del campo, si filtra mentre scrivi, si sceglie con clic, tocco o frecce e Invio; la linea mostra solo quelle della marca indicata, con un avviso se la marca non ne ha ancora. |
| 8.0.0 | 14 dic, 16:50 | Prima versione con la numerazione MAGGIORE.MINORE.PATCH; maggiore perché cambia il database. Anagrafica alimenti: nuovo campo **Linea prodotto**, legato alla marca con relazione 1:N (una marca, N linee). Nel modulo la marca propone quelle esistenti e la linea propone solo le linee della marca indicata; una linea senza marca non è accettata e la grafia di marche e linee già presenti viene riusata. La linea compare accanto alla marca nell'elenco ed è cercabile. Nel file Excel può essere abbinata una colonna facoltativa “Linea prodotto”. Schema database 18: tabelle `marca` e `linea_prodotto` e colonne `alimento.marca_id` e `alimento.linea_id`. |
| 7.7 | 14 dic, 16:35 | Anagrafica alimenti: le colonne mostrano i **grammi per unità di vendita** e i **grammi per unità di consumo** (il nome dell'unità compare passando sopra al valore). Nel modulo di modifica c'è il campo **Grammi per UdV**, che aggiorna la quantità nel testo dell'unità di vendita (es. “Busta 750 g”). |
| 7.6 | 14 dic, 16:25 | Anagrafica alimenti: tolta l'indicazione della presenza in dispensa (colonna e riepilogo); la tabella mostra le colonne **Unità di vendita** e **Unità di consumo** (con i grammi). |
| 7.5 | 14 dic, 16:15 | Nuovo box **Anagrafica alimenti** in Anagrafiche: elenco con ricerca (descrizione, marca, tipo, codice) e filtro per tipo, valori per 100 g, unità di consumo e numero di confezioni in dispensa; **Nuovo alimento**, **Modifica** (le modifiche valgono anche per le confezioni di dispensa e integratori e per le voci dei pasti) ed **Elimina** (solo se l'alimento non è usato in dispensa, integratori, Cancellati o pasti), tutte annullabili. Le voci aggiunte o modificate a mano prevalgono sul file Excel ai nuovi caricamenti. Schema database 17. |
| 7.4 | 11 dic, 15:30 | Riga di separazione più marcata tra fattore correttivo e schemi; “Schemi dietetici” rinominato **Target Nutrizionali**. Il titolo dei pasti passa sopra il box “Aggiungi alimenti ai pasti” (nella scheda Allenamento e Parametri diventa **Integrazione allenamento**; nelle giornate resta “Pasti della giornata N”). Il box **Aggiungi alimenti ai pasti** è comprimibile; lo stato resta dopo la ricarica e si riapre da solo quando scegli “Aggiungi” da Anagrafiche. |
| 7.3 | 11 dic, 15:15 | Obiettivi Nutrizionali: riga di separazione tra il fattore correttivo allenamento e gli schemi; il titolo “Schemi dietetici” passa subito prima della griglia degli schemi, con lo stesso stile di “Fattore correttivo allenamento”. |
| 7.2 | 11 dic, 15:05 | Box “Parametri personali” rinominato **Obiettivi Nutrizionali**; “Fattore da uscita in bici” rinominato **Fattore correttivo allenamento**, con righe e colonne invertite (colonne Durata e Potenza media; righe Obiettivo, Effettivo, Coefficiente, Calcolato, Utilizzato). L'**effettivo** non si scrive più qui: viene dalla durata e dalla potenza media del box Allenamento, e cambiandole il fattore e lo schema in uso si aggiornano. I valori effettivi scritti in precedenza passano al box Allenamento se lì sono vuoti. |
| 7.1 | 11 dic, 14:45 | Scheda rinominata **Allenamento e Parametri**, ora ordinata in tre box: **Dati fisici** (sesso, età, altezza, peso, metabolismo basale e IMC) in un box separato; **Allenamento** con solo durata e potenza media (e il calcolo dei CHO Pre-In in g/h), senza il riepilogo dei pasti; **Parametri personali** (fattore da uscita in bici, schemi, obiettivi e limiti). Seguono i pasti Pre-In e Post. |
| 7.0 | 11 dic, 14:25 | **Salva** sempre visibile in testata, accanto al selettore Giornate · Anagrafiche · Dati, anche nelle pagine Anagrafiche e Dati; l'esito del salvataggio compare nella barra in basso. |
| 6.9 | 11 dic, 14:15 | Navigazione in testata: un selettore con **Giornate · Anagrafiche · Dati**, sempre visibile e selezionabile, con la voce corrente evidenziata (al posto di “Torna alle giornate” e dei pulsanti che sparivano). “Giornate” riporta alla scheda lasciata, giornata o allenamento. |
| 6.8 | 11 dic, 13:55 | Nuova pagina **Dati**, con il pulsante accanto ad Anagrafiche: vi passano le sezioni Database SQLite, OneDrive e File Excel (caricamento e abbinamento di fogli e colonne). Anagrafiche resta con Dispensa, Integratori e Cancellati. Da ciascuna delle due pagine si passa direttamente all'altra; i rimandi “carica il file Excel o apri il database” portano a Dati. |
| 6.7 | 11 dic, 13:40 | La sezione **Parametri personali** (dati fisici, fattore da uscita in bici, schemi dietetici, obiettivi e limiti) passa da Anagrafiche all'inizio della scheda **Allenamento**, sopra il riepilogo; resta comprimibile e i suoi messaggi compaiono nella barra in basso. |
| 6.6 | 11 dic, 13:30 | Aggiunta di alimenti in **Dispensa** (e in Integratori) senza passare dal file Excel: “+ Aggiungi alimento” apre un modulo con codice a barre (cercato nell'anagrafica, con anteprima di nome, marca, UdV e UdC), data di scadenza, numero di unità di vendita (una confezione per ciascuna), unità di consumo e grammi per UdC facoltativi e dispensa di appartenenza facoltativa. Annullabile. Gli articoli aggiunti a mano restano anche quando ricarichi il file Excel. Schema database 16. |
| 6.5 | 11 dic, 13:05 | Sezioni Dispensa e Integratori: nuovo filtro **Rimanenza** (Tutti / Rimanenza 0, con il conteggio) per trovare le confezioni finite, e pulsante **Pulisci filtri** che azzera ricerca, scadenza, stato d'uso, rimanenza, dispensa di appartenenza e marca (attivo solo con filtri impostati). |
| 6.4 | 11 dic, 12:50 | Eliminazione dalla dispensa: le voci dei pasti (giornate, giornate salvate e allenamento) che usano l'articolo restano, ma in **rosso**, con **DELETED** dopo la descrizione e **quantità 0**, non modificabile. Annulla o Ripristina dai Cancellati rimettono la quantità precedente (nella stessa sessione). Dopo la cancellazione definitiva la voce resta marcata. Anche nell'esportazione del pasto e nel report PDF. |
| 6.3 | 10 dic, 21:00 | Report PDF: la giornata è quella della scheda da cui lo crei (Giornata 1 o 2), senza finestra di scelta; accanto al pulsante “Report PDF” c’è il flag “con Allenamento”, attivo per impostazione predefinita. |
| 6.2 | 10 dic, 20:45 | **Report PDF** della giornata alimentare: pulsante “Report PDF…” nel totale della giornata, con scelta della giornata (Giornata 1, Giornata 2 o una giornata salvata) e dell’allenamento. Il PDF (A4) riporta totale e obiettivi (consumato, obiettivo, differenza, % e g/kg), ripartizione per pasto, i pasti con gli alimenti (quantità, unità, grammi, kcal, CHO, PRO, FAT, zuccheri, sale, fibre) e l’allenamento (durata, potenza, CHO Pre-In g/h con il calcolo, pasti Pre-In e Post). |
| 6.1 | 10 dic, 19:15 | Correzione della 6.0: nella testata della scheda Allenamento si inseriscono **durata** (h:mm) e **potenza media** (W) dell'allenamento; il riepilogo calcola i carboidrati del pasto Pre-In **per ora** (g/h) invece che per kg, con la nota del calcolo (CHO Pre-In ÷ durata in ore). Schema database 15. |
| 6.0 | 10 dic, 19:00 | Riepilogo della scheda Allenamento: carboidrati del pasto Pre-In per kg di peso (g/kg), con la nota del calcolo (CHO Pre-In in g ÷ peso dei Parametri personali). Senza peso indica dove inserirlo. |
| 5.9 | 10 dic, 18:45 | Nuova dispensa **Integratori**: si carica da un terzo foglio facoltativo del file Excel, con la stessa struttura della Dispensa e collegato all'anagrafica alimenti tramite il barcode (abbinamento di fogli e colonne ricordato come gli altri). In Anagrafiche ha una sezione propria con griglia, ricerca, filtri, conteggio, In uso, rimanenza, UdC ed Elimina; nel riquadro di aggiunta è una nuova fonte "Integratori" accanto a Dispensa e Anagrafica, con i filtri Stato d'uso e Dispensa di appartenenza. Aggiorna Dispensa scala anche gli integratori usati nella giornata. Schema database 14. |
| 5.8 | 10 dic, 18:15 | Scheda Allenamento riorganizzata come le giornate: due pasti, Pre-In e Post, composti con gli alimenti della dispensa tramite il riquadro di aggiunta, con totali, grafici, ordinamento ed esportazione. In cima un riepilogo kcal/CHO/PRO/FAT dei due pasti. Il totale di ciascun pasto resta selezionabile come alimento nelle giornate (“Allenamento Pre-In”, “Allenamento Post”, 1 porzione). Database allo schema 13: l'allenamento è la giornata con scheda 3 e i pasti tr_pre e tr_post; la tabella dei valori scritti a mano non c'è più. |
| 5.7 | 10 dic, 17:45 | La sezione Allenamento non è più un pasto: diventa una terza scheda accanto a Giornata 1 e Giornata 2, con le righe Pre-In e Post di entrambe le giornate. I valori restano legati alla loro giornata e si aggiungono ai pasti dalla ricerca come prima. |
| 5.6 | 10 dic, 17:30 | Testata della pagina principale: sotto il titolo la sorgente dei dati (file Excel, database o OneDrive) con data e ora dell'ultimo caricamento, e un avviso quando esiste una versione più recente (database su OneDrive salvato da un altro dispositivo, o file aperto modificato altrove), con il pulsante per riaprirla. Il controllo si ripete quando torni sull'app. |
| 5.5 | 10 dic, 17:15 | Corretto: la sezione Allenamento non si comprimeva. Ora si chiude e si riapre dal titolo come i pasti, e lo stato resta salvato. |
| 5.4 | 10 dic, 17:10 | Sezione Allenamento: al posto dei pulsanti "Aggiungi a…" ogni riga ha **Azzera**, che svuota CHO, PRO, FAT e kcal della riga (con Annulla). Le righe si aggiungono ai pasti dalla ricerca; le voci già aggiunte restano. |
| 5.3 | 10 dic, 17:15 | Nuova sezione **Allenamento** dopo i pasti, con le righe **Pre-In** e **Post** in cui scrivere a mano CHO, PRO, FAT e kcal (kcal calcolate da CHO, PRO e FAT se lasciate vuote). Ogni riga si aggiunge a un pasto come alimento (porzione), dal pulsante "Aggiungi a…" o dalla ricerca; la sezione non conta nei totali finché la riga non è aggiunta. Valori salvati per giornata. Schema database 12. Corretto l'allargamento delle schede dei pasti su iPhone. |
| 5.2 | 10 dic, 13:20 | Tolta la casella "Calcola in g/kg sul peso": gli schemi si applicano sempre con i grammi al giorno della tabella (le colonne g/kg restano come riferimento). Uno schema applicato in g/kg nelle versioni precedenti viene riapplicato in grammi all'apertura. |
| 5.1 | 10 dic, 13:15 | Fattore da uscita in bici: la riga Fattore diventa **Calcolato** (media dei coefficienti) e sotto c'è **Utilizzato**, dove indicare un fattore manuale che prende il posto del calcolato; se vuoto si usa il calcolato (senza dati, ×1). Il pulsante ×1 imposta il manuale a 1, "Usa il calcolato" lo toglie. Il campo Fattore separato non c'è più. Schema database 11. |
| 5.0 | 10 dic, 13:05 | Nuova tabella **Fattore da uscita in bici** negli Schemi dietetici: durata (h:mm) e potenza media (W) con obiettivo ed effettivo; coefficiente = effettivo ÷ obiettivo e fattore = media dei coefficienti disponibili (tra ×0,5 e ×2), applicato subito allo schema in uso. Pulsante "Svuota uscita". Schema database 10. |
| 4.9 | 10 dic, 12:50 | Obiettivi giornalieri: sotto la voce **Giornata** compaiono lo schema di partenza (con l'indicazione g/kg sul peso, se usata) e il fattore applicato, per esempio "Allenamento 3h · fattore ×0,8". |
| 4.8 | 10 dic, 12:45 | Obiettivi giornalieri su quattro righe: **Giornata** (schema con fattore, non toccata dai limiti), **Limiti**, nuova riga **Finale** con i valori dopo i limiti e il ricalcolo dei carboidrati (valori cambiati evidenziati) e **Quota kcal** riferita al Finale. Le giornate si confrontano con il Finale. |
| 4.7 | 10 dic, 12:20 | Obiettivi giornalieri: la riga **Giornata** è il risultato e non si modifica più a mano. Nuova riga **Limiti** per proteine e grassi, in grammi o in g/kg, con priorità sullo schema: i carboidrati si ricalcolano per mantenere le calorie totali (avviso se proteine e grassi da soli le superano). Pulsante "Togli i limiti". Schema database 9. |
| 4.6 | 10 dic, 12:10 | Obiettivi giornalieri in tabella come gli schemi dietetici: una riga con CHO, PRO, FAT in g e in g/kg (entrambi modificabili, l'altro si aggiorna con il peso) e kcal, più la riga "Quota kcal". Tolto il selettore grammi totali / g/kg. Su smartphone le tabelle mostrano tutte le colonne con scorrimento orizzontale. |
| 4.5 | 10 dic, 12:00 | Obiettivi giornalieri di carboidrati, proteine e grassi espressi in **grammi totali** o in **g/kg di peso** (selettore "Esprimi i macronutrienti in"), al posto delle percentuali; sotto ogni valore l'equivalente (g/kg o grammi) e la quota sulle calorie. Con i tre macronutrienti impostati le calorie si calcolano da sole. Gli obiettivi in % già salvati vengono convertiti in grammi. Schema database 8. |
| 4.4 | 10 dic, 11:45 | Nuovo calcolo del fattore: obiettivo = Base + fattore × (schema scelto − Base), per carboidrati, proteine e grassi, in g/die o in g/kg sul peso. Sotto 1 avvicina lo schema a Base, sopra 1 lo allontana; su Base non ha effetto. |
| 4.3 | 10 dic, 11:40 | Obiettivi giornalieri limitati a calorie, carboidrati, proteine e grassi: tolti i limiti di zuccheri, sale e fibre dai Parametri personali e dal riquadro Obiettivi personali del totale. |
| 4.2 | 10 dic, 11:35 | Il fattore non modifica più la tabella degli schemi dietetici: si applica solo agli obiettivi giornalieri. Al posto delle scelte rapide resta il solo pulsante ×1, che riporta il fattore a 1. |
| 4.1 | 10 dic, 11:15 | Schemi dietetici: **fattore** di riduzione o moltiplicazione (da ×0,5 a ×2, con scelte rapide ×0,8–×1,2) applicato a carboidrati, proteine e grassi nella stessa proporzione, in g/die o in g/kg; con uno schema in uso lo riapplica subito, con Annulla. Il nome dello schema riporta il fattore (es. "Base ×0,9"). Schema database 7. |
| 4.0 | 10 dic, 10:00 | **Sincronizzazione con OneDrive** tramite Microsoft Graph: accesso con account Microsoft personale (OAuth 2.0 con PKCE, senza server), un solo database `App/KCalc/KCalc.sqlite` aggiornato da "Salva" su iPhone e computer. Controllo delle versioni con eTag: avviso se un altro dispositivo ha salvato dopo l'ultima apertura e richiesta di conferma prima di sovrascrivere. Funziona dalla versione su GitHub Pages. |
| 3.9 | 9 dic, 19:20 | Totale della giornata: nei riquadri di carboidrati, proteine e grassi compare anche la quantità in **g/kg** di peso corporeo (dal peso dei Parametri personali; senza peso, un promemoria). |
| 3.8 | 9 dic, 19:15 | Grafico dell'andamento nella giornata a **linee curve** (monotone, senza oscillazioni sotto lo zero) con quattro serie su un solo asse in kcal: calorie totali e calorie da carboidrati, proteine e grassi; legenda e dettaglio al passaggio con grammi e kcal di ciascun macronutriente. |
| 3.7 | 9 dic, 19:10 | Valori nutrizionali sempre nell'ordine kcal, carboidrati, proteine, grassi (poi zuccheri, saturi, fibre, sale) in tutta l'app: griglia ed esportazione dei pasti, riepiloghi, legende delle torte, riquadri e ripartizione del totale, obiettivi, parametri personali, dispensa, mappatura del file Excel e colonne delle viste SQL. |
| 3.6 | 9 dic, 19:20 | Parametri personali: **schemi dietetici** pronti (Base, Allenamento 2h, 3h, 4h+) con CHO, PRO, FAT in g/die e g/kg e kcal; **Applica** imposta calorie e ripartizione dei macronutrienti, in grammi al giorno o calcolati sul peso (g/kg × peso), con Annulla. Accanto alle percentuali compaiono i grammi equivalenti. Corretto un allargamento della pagina Anagrafiche su iPhone. Schema database 6. |
| 3.5 | 9 dic, 19:05 | Nuova sezione **Parametri personali** nelle Anagrafiche: sesso, età, altezza e peso con metabolismo basale (Mifflin-St Jeor) e IMC; obiettivi di calorie, ripartizione di proteine, carboidrati e grassi, massimo di zuccheri e sale, minimo di fibre. Nel totale della giornata, riquadro **Obiettivi personali** con consumato, obiettivo, barra e scostamento. Schema database 5 (tabella `profilo`). |
| 3.4 | 9 dic, 13:20 | Smartphone: ogni alimento del pasto torna su una sola riga con tutte le colonne; la tabella scorre in orizzontale con il nome fisso a sinistra; intestazioni ordinabili anche da telefono (tolti il pulsante "+" e il menu "Ordina per"). |
| 3.3 | 9 dic, 12:55 | Selezione da anagrafica: aggiunta l'opzione **Valori Riferimento** accanto a Generico; con entrambe attive valgono tutte e due le marche. |
| 3.2 | 9 dic, 12:46 | Suggerimenti di ricerca: tolta l'indicazione "in uso / non in uso"; resta il pallino rosso/verde. |
| 3.1 | 9 dic, 12:42 | Suggerimenti dalla dispensa raggruppati per alimento, scadenza e unità di consumo, con il numero di confezioni in dispensa; la scelta usa la confezione già aperta con meno rimanenza. |
| 3.0 | 9 dic, 12:19 | Filtro **Generico** trasformato in opzione singola, come In uso. |
| 2.9 | 9 dic, 12:17 | Filtro **In uso** come opzione singola (selezionata: solo in uso; non selezionata: tutti); etichetta "Generico" senza conteggio. |
| 2.8 | 9 dic, 12:12 | Filtri di selezione riorganizzati: In uso Sì/No in dispensa, solo Generico in anagrafica (tolti Tipo e Marca). Colonne del pasto riordinate (g, Carb., Prot., Grassi, kcal, Zucch., Sale, Fibre) con la nuova colonna **Zuccheri**. Su smartphone i nutrienti oltre g e kcal si aprono con "+". |
| 2.7 | 8 dic, 09:40 | Pulsante **Esporta** per ogni pasto: Copia tabella (incollabile in Excel, Word, Outlook) e Scarica CSV, con riga di totale e nell'ordinamento scelto. |

## Versioni 2.0–2.6 (3 dicembre 2026)

| Versione | Data | Modifiche |
| --- | --- | --- |
| 2.6 | 3 dic, 21:40 | Griglie dei pasti ordinabili cliccando le intestazioni (crescente, decrescente, ordine di inserimento); su smartphone menu "Ordina per". Ordinamento salvato per pasto nella sessione. |
| 2.5 | 3 dic, 21:30 | Colonna Alimento dei pasti: tolta anche la marca, resta solo il nome. |
| 2.4 | 3 dic, 21:25 | Colonna Alimento dei pasti ridotta a nome e marca; tolte etichette, tipo, barcode e unità di vendita. |
| 2.3 | 3 dic, 21:05 | Filtro Scadenza della dispensa: aggiunti "Entro 7 giorni" ed "Entro 15 giorni", tolto "Più avanti". Corretto un errore della griglia modificando Rimanenza o QdC. |
| 2.2 | 3 dic, 20:55 | Nuova colonna **Rimanenza** in dispensa (grammi o ml rimasti, modificabile). "Aggiorna Dispensa" scala i grammi consumati senza doppi conteggi, con Annulla. Schema database 4. |
| 2.1 | 3 dic, 20:40 | Tolta la colonna Marca dalla griglia della dispensa; aggiunto il filtro Marca. |
| 2.0 | 3 dic, 20:25 | Dispensa: pulsanti Aggiungi ed Elimina spostati dopo la colonna In uso. |

## Versioni 1.0–1.9 (3 dicembre 2026)

| Versione | Data | Modifiche |
| --- | --- | --- |
| 1.9 | 3 dic, 20:18 | Sezioni Dispensa e Cancellati comprimibili. |
| 1.8 | 3 dic, 19:35 | Eliminare dalla dispensa sposta l'articolo nella sezione **Cancellati**, non selezionabile nei pasti; Ripristina e Cancella definitivamente. Schema database 3. |
| 1.6–1.7 | 3 dic, 19:23 | Colonna Tot espressa nell'unità dell'UdV; un'UdV solo numerica vale grammi (niente conversione in kg né "pz"). |
| 1.5 | 3 dic, 19:20 | Pulsante **Conteggia Alimenti** con colonne Num e Tot: raggruppa per alimento e scadenza, Tot = Num × UdV. |
| 1.3–1.4 | 3 dic, 19:10 | "Svuota giornata" spostato nel riquadro del totale; "Aggiorna in uso in dispensa" rinominato "Aggiorna Dispensa". |
| 1.2 | 3 dic, 19:06 | Pulsante Salva anche nella pagina delle giornate; colonne della dispensa senza Tipo, con Marca e Dispensa in fondo. |
| 1.1 | 3 dic, 19:00 | Pulsante **Anagrafiche** che apre una pagina con database SQLite, file Excel e dispensa. |
| 1.0 | 3 dic, 12:18 | Data e versione in calce alla pagina; icona accanto al nome in testata. |

Per 1.3, 1.4, 1.6 e 1.7 non resta un registro separato: sono raggruppate con la versione successiva conservata.

## Sviluppo iniziale, prima della 1.0 (2–3 dicembre 2026)

La base dell'app è nata in questa fase, senza numero di versione. Le funzioni, nell'ordine in cui sono arrivate:

1. **Giornata alimentare**: 6 pasti (colazione, spuntino mattina, pranzo, spuntino pomeriggio, cena, spuntino serale) con alimenti da Excel, totali per pasto e per giornata, torta dei macronutrienti.
2. **Anagrafica e dispensa**: due fogli Excel collegati dal barcode; scadenze, unità di consumo sostitutiva, stato "in uso" e dispensa di appartenenza come filtri; alimenti anche senza barcode.
3. **Composizione**: quantità decimali, scelta anche dall'anagrafica con filtri per tipo e marca, alimenti scaduti consentiti, rimozione delle voci, semaforo rosso/verde per lo stato d'uso.
4. **Organizzazione**: pasti comprimibili, due giornate in parallelo, mappatura dei campi Excel salvata.
5. **Smartphone**: impaginazione a schede per iPhone e uso con OneDrive.
6. **Database SQLite**: anagrafiche, dispensa e giornate in un unico file; preparazione velocizzata; sessione di lavoro salvata in automatico.
7. **Giornate generiche**: senza date, salvataggio con nome facoltativo, tutto su SQLite.
8. **Ricerca unica**: ricerca e aggiunta nel riquadro dei filtri con scelta del pasto; grafico a linea delle calorie nel totale comprimibile.
9. **Nome KCalc**: app e database rinominati (KCalc.sqlite).
10. **Griglia della dispensa**: UdV e UdC, valori per unità di consumo, QdC e In uso modificabili, eliminazione degli articoli, pulsante per aggiornare gli articoli in uso dalla giornata.
11. **Salvataggio**: Salva e Salva come sul file del database.
12. **Pubblicazione**: pacchetto PWA per GitHub Pages, icona della bilancia azzurra con tasti da calcolatrice, tolti i dati di esempio.

## Schema del database SQLite

Lo schema attuale è il 19. I database salvati con uno schema precedente si aprono senza conversioni: le colonne nuove partono vuote.

| Schema | Versione app | Modifiche |
| --- | --- | --- |
| 19 | 9.0.0 | `profilo.ftp_w` (FTP, potenza di soglia in W) e `giornata.struttura_allenamento` (struttura testuale dell'allenamento schedulato, anche ricavata da file .FIT). |
| 18 | 8.0.0 | Nuove tabelle `marca` (nome univoco) e `linea_prodotto` (N linee per marca, univoche per marca); in `alimento` le colonne `marca_id` e `linea_id` (la colonna testuale `marca` resta per compatibilità); `v_dispensa` espone `linea_prodotto`. |
| 17 | 7.5 | `alimento.manuale`: 1 = alimento aggiunto o modificato a mano nell'anagrafica, prevale sul file Excel ai nuovi caricamenti. |
| 16 | 6.6 | `dispensa.manuale`: 1 = articolo aggiunto a mano dal modulo della dispensa, conservato ai nuovi import da Excel. |
| 15 | 6.1 | `giornata.durata_min` e `giornata.potenza_w`: durata e potenza media dell'allenamento (giornata con scheda 3). |
| 14 | 5.9 | `dispensa.integratore` (1 = dispensa Integratori, 0 = dispensa alimenti); la vista `v_dispensa` ha la colonna `sezione`. |
| 13 | 5.8 | `giornata.scheda` ammette 3 = allenamento; nuovi pasti `tr_pre` e `tr_post` (Allenamento Pre-In e Post); tolta la tabella `allenamento` (i valori scritti a mano dei database precedenti non vengono letti). |
| 12 | 5.3 | Tabella `allenamento` (giornata, riga pre/post, carboidrati, proteine, grassi, kcal): valori dell'allenamento per giornata. |
| 11 | 5.1 | `profilo.fattore_manuale` (fattore indicato a mano; NULL = calcolato dall'uscita). |
| 10 | 5.0 | `profilo.bici_durata_obiettivo_min`, `bici_durata_effettiva_min`, `bici_potenza_obiettivo_w`, `bici_potenza_effettiva_w` (uscita in bici per il calcolo del fattore). |
| 9 | 4.7 | `profilo.limite_proteine_g` e `limite_grassi_g` (limiti con priorità sullo schema; i carboidrati si ricalcolano). |
| 8 | 4.5 | `profilo.carboidrati_g`, `proteine_g`, `grassi_g` (obiettivi in grammi al giorno, al posto delle percentuali) e `obiettivi_per_kg` (1 = mostrati in g/kg). |
| 7 | 4.1 | `profilo.fattore_schema` (fattore applicato allo schema dietetico; NULL = 1). |
| 6 | 3.6 | `profilo.schema_dietetico` (base, all2, all3, all4; NULL = obiettivi personalizzati) e `profilo.schema_su_peso` (1 = grammi calcolati in g/kg sul peso). |
| 5 | 3.5 | Tabella `profilo` (una riga): sesso, età, altezza, peso, calorie obiettivo, percentuali di proteine, carboidrati e grassi, massimo di zuccheri e sale, minimo di fibre. |
| 4 | 2.2 | `dispensa.rimanenza` (grammi o ml rimasti; NULL = confezione intera), `voce.scalato` (grammi già scalati con Aggiorna Dispensa); la vista `v_dispensa` espone la rimanenza. |
| 3 | 1.8 | `dispensa.eliminato` (data e ora di eliminazione; NULL = in dispensa); `v_dispensa` mostra solo gli articoli non eliminati. |
| 2 | prima della 1.0 | Tabelle `meta`, `pasto`, `alimento`, `dispensa`, `giornata`, `voce` e viste `v_dispensa`, `v_voce`, `v_totale_pasto`, `v_totale_giornata`; giornate generiche con nome facoltativo e scheda 1/2. |

Le preferenze di lavoro (filtri, sezioni compresse, ordinamento dei pasti) sono salvate in `meta` come sessione e non richiedono modifiche di schema.
