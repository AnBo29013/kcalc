# KCalc – Storico delle versioni

Aggiornato al 9 dicembre 2026 · versione corrente 3.4

KCalc è alla versione 3.4 (9 dicembre 2026): 25 versioni numerate in tre giornate di sviluppo, precedute da una fase iniziale non numerata.

KCalc è un'app personale in un solo file HTML per comporre giornate alimentari di 6 pasti dagli alimenti della dispensa e dell'anagrafica, con totali nutrizionali e dati salvati in SQLite. Ogni versione è distribuita in tre forme: artefatto claude.ai, KCalc.html per OneDrive personale e KCalc-web.zip per GitHub Pages. Le tabelle sono in ordine dalla versione più recente; gli orari sono quelli di rilascio, ora di Roma.

## Versioni 2.7–3.4 (8–9 dicembre 2026)

| Versione | Data | Modifiche |
| --- | --- | --- |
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

Lo schema attuale è il 4. I database salvati con uno schema precedente si aprono senza conversioni: le colonne nuove partono vuote.

| Schema | Versione app | Modifiche |
| --- | --- | --- |
| 4 | 2.2 | `dispensa.rimanenza` (grammi o ml rimasti; NULL = confezione intera), `voce.scalato` (grammi già scalati con Aggiorna Dispensa); la vista `v_dispensa` espone la rimanenza. |
| 3 | 1.8 | `dispensa.eliminato` (data e ora di eliminazione; NULL = in dispensa); `v_dispensa` mostra solo gli articoli non eliminati. |
| 2 | prima della 1.0 | Tabelle `meta`, `pasto`, `alimento`, `dispensa`, `giornata`, `voce` e viste `v_dispensa`, `v_voce`, `v_totale_pasto`, `v_totale_giornata`; giornate generiche con nome facoltativo e scheda 1/2. |

Le preferenze di lavoro (filtri, sezioni compresse, ordinamento dei pasti) sono salvate in `meta` come sessione e non richiedono modifiche di schema.
