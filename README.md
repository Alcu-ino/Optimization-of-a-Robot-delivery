# Optimization of a Robot delivery

Pianificazione delle consegne di un robot elettrico in un campus reale, formulata come **E-VRPTW a veicolo singolo** con:

- **più viaggi**: il robot torna al deposito quando il peso dei pacchi supera la sua capacità di carico;
- **finestre temporali morbide**: la consegna fuori dalla finestra rigida è vietata, il ritardo oltre la finestra morbida è penalizzato;
- **consegne opzionali**: un pacco non consegnato è ammesso ma penalizzato fortemente;
- **vincolo di batteria**: lo stato di carica (SOC) non scende mai sotto il 20% della capacità.

Il modello è un MILP su **rete spazio-temporale (TEN)**, costruita a partire dalla mappa OpenStreetMap del campus. In alternativa al grounding nominale, le distanze possono essere calcolate in versione **robusta** con il metodo di Bertsimas e Sim.

## Architettura implementativa

Il progetto è composto da **due catene di script MATLAB**, che si passano i dati tramite variabili nel workspace e file su disco. AMPL con CPLEX è richiamato da MATLAB attraverso l'API Java.

- La **catena principale** costruisce l'istanza reale, la risolve ed esegue le analisi di sensitività e le frontiere di Pareto.
- La **catena di scalabilità** condivide con la prima solo il grounding spaziale e il modello. Genera da sé istanze di dimensione crescente e misura il tempo di soluzione.

### Catena principale

```mermaid
flowchart LR
    G["<b>groundingMap.m</b><br/>mappa in archi fisici"]
    M["<b>main.m</b><br/>TEN, .dat, CPLEX"]
    L["<b>lancia_sensitivita.m</b><br/>esegue gli script"]
    A["<b>analisi.m</b><br/>grafici e frontiere"]

    OSM[("<b>lib/export.osm</b><br/>mappa OSM del campus")]
    MOD[("<b>Ampl_Main.mod</b><br/>modello MILP")]
    RUN[("<b>analisi/*.run</b><br/>sensitività, Pareto")]

    G -- "nomi, archi" --> M
    M -- "archi_temp.dat" --> L
    L -- "out_*.txt" --> A

    OSM --> G
    MOD --> M
    MOD --> L
    RUN --> L

    style M fill:#e8eefc,stroke:#1f3fa8,stroke-width:2px
```

*In alto gli script nell'ordine di esecuzione, con il dato che ciascuno passa al successivo; i nodi cilindrici sono i file che leggono. `main.m` è il passo centrale: costruisce la rete, scrive i dati e risolve il modello.*

### Catena di scalabilità

```mermaid
flowchart LR
    G["<b>groundingMap.m</b><br/>mappa in archi fisici"]
    S["<b>lancia_scalabilita.m</b><br/>dati di base, controlli"]
    R["<b>scalabilita_*.run</b><br/>4 esperimenti"]
    GR["<b>grafici_scalabilita.m</b><br/>tempo e gap"]

    PF[("<b>file di persistenza</b><br/>scal_*.dat, aperture/rete_k.dat")]
    MOD[("<b>Ampl_Main.mod</b><br/>modello MILP, invariato")]

    G -- "nomi, archi" --> S
    S --> R
    R -- "out_scal_*.txt" --> GR
    R -. "risultati clienti → controllo, soluzione nota" .-> S

    S --> PF
    PF --> R
    MOD --> R

    style S fill:#e8eefc,stroke:#1f3fa8,stroke-width:2px
```

*`lancia_scalabilita.m` scrive i file di persistenza, lancia i quattro script AMPL e, fra il primo e gli altri, controlla i risultati e passa la soluzione già nota (freccia tratteggiata). I `.run` eseguono i cicli e scrivono i risultati; i grafici li produce `grafici_scalabilita.m`.*

## Requisiti

- **MATLAB** con Mapping Toolbox (`wgs84Ellipsoid`, `distance`, `readgeotable`, `geoplot`) e tipo `dictionary` (R2022b o successivo).
- **AMPL** con l'API per MATLAB (classi `com.ampl.AMPL`) e solver **CPLEX**.
- Variabile d'ambiente `AMPL_HOME` con la cartella di installazione di AMPL. Se manca, gli script usano un percorso predefinito locale.
- **API di AMPL per MATLAB installata e attivata**: gli script creano oggetti `com.ampl.AMPL`, quindi il file `.jar` dell'API deve essere nel percorso Java di MATLAB. Va eseguito una volta lo script di installazione (`setUp`) del pacchetto API; impostare `AMPL_HOME` da solo non basta.
- **Licenza CPLEX completa o accademica**: il modello conta circa 60 000 variabili e 75 000 vincoli, oltre i limiti delle versioni di prova di AMPL e CPLEX.
- Sistema Linux o macOS: gli script `.run` creano le cartelle con `mkdir -p` e usano percorsi con `/`.

### Avvio

1. Impostare `AMPL_HOME` (ad esempio in `~/.bashrc` o `~/.zshrc`, oppure in MATLAB con `setenv('AMPL_HOME', '/percorso/di/ampl')`). Se manca, gli script usano un percorso predefinito della macchina di sviluppo, che altrove non esiste.
2. In MATLAB, **impostare come cartella corrente la cartella principale del progetto** e lanciare gli script da lì. `analisi/analisi.m` e `analisi/scalabilita/grafici_scalabilita.m` costruiscono i percorsi a partire da `pwd`.

## Struttura del repository

```text
Optimization-of-a-Robot-delivery/
|-- groundingMap.m          # 1. mappa OSM -> archi fisici (nominale o robusto)
|-- main.m                  # 2. TEN, controlli sui dati, scrittura .dat, risoluzione, risultati
|-- Ampl_Main.mod           # modello MILP (unico, usato da entrambe le catene)
|-- archi_temp.dat          # dati generati da main.m
|-- lancia_sensitivita.m    # 3. esegue gli script AMPL di sensitività e Pareto
|-- lancia_scalabilita.m    # catena di scalabilità: dati, controlli, lancio dei .run
|-- stochasticGroundingMap.m     # versione precedente del grounding robusto, non più usata
|-- funzioni/
|   |-- NodiSpaceTime.m           # nodi (luogo, slot) dagli orari di apertura
|   |-- ArchiSpaceTime.m          # archi di movimento e di attesa
|   |-- Periodo.m                 # slot -> fascia oraria (1, 2, 3)
|   |-- TimeWindow.m              # estremi di un intervallo da dizionario
|   |-- estraiEstremi.m           # "N1@N10" -> ("N1", "N10")
|   |-- amplNode.m                # "N1:4" -> "N1_4" per AMPL
|   |-- robustShortestPath.m      # cammino minimo robusto (Bertsimas-Sim)
|   |-- TempoPercorrenzaTau.m     # non più richiamata
|   `-- archi_temp.dat            # copia residua, non usata
|-- analisi/
|   |-- analisi_sens_batteria.run        # sensitività alla capacità batteria
|   |-- analisi_pareto_pesi_<A>_<B>.run  # 5 frontiere di Pareto a coppie
|   |-- out_*.txt                        # risultati degli script
|   |-- analisi.m           # 4. grafici di sensitività e frontiere
|   `-- scalabilita/        # catena di scalabilità (dettaglio sotto)
|-- lib/
    |-- export.osm              # mappa usata
    |-- campus.osm              # mappa alternativa, non usata
    `-- openstreetmap/          # libreria di terze parti, non usata
`-- RELAZIONE/
    |-- OptimizationOfARobotDelivery.pdf   # relazione
    `-- Presentazione.pdf                  # slide
```

Contenuto di `analisi/scalabilita/`:

```text
grafici_scalabilita.m        # grafici di tempo e gap
scalabilita_clienti.run      # esperimento 1: numero di clienti
scalabilita_pacchi.run       # esperimento 2: pacchi per cliente
scalabilita_finestre.run     # esperimento 3: larghezza della finestra di consegna
scalabilita_apertura.run     # esperimento 4: durata dell'orario di apertura
scal_base.dat                # scenario di base: rete, stazioni, robot, batteria
scal_param.dat               # parametri dello studio e ordine casuale dei clienti
scal_meta.dat                # scenario intermedio (floor(n/2) clienti) e sua soluzione
scal_aperture.dat            # elenco dei passi dell'esperimento apertura
aperture/rete_k.dat          # rete spazio-temporale del passo k dell'apertura
scenari/<passo>.dat          # dati del singolo passo, scritti dai .run
out_scal_*.txt               # una riga per passo (vedi tabella più sotto)
```

## Flusso di esecuzione

Catena principale:

```matlab
>> groundingMap     % crea nel workspace: nomi, archi
>> main             % crea archi_temp.dat, risolve, mostra i risultati
>> lancia_sensitivita% crea analisi/out_*.txt
>> run('analisi/analisi.m')   % dalla cartella del progetto
```

Catena di scalabilità:

```matlab
>> lancia_scalabilita   % esegue groundingMap.m se nomi e archi mancano,
                        % lancia i 4 esperimenti e alla fine grafici_scalabilita.m
```

| Passo | Script | Ingresso | Uscita |
|---|---|---|---|
| 1. Grounding spaziale | `groundingMap.m` | `lib/export.osm`, coordinate delle entrate | variabili `nomi` (21 nomi) e `archi` (420 archi fisici con costo, energia e tempo per fascia); mappa con entrate e incroci; tabella dell'euristica sulle stazioni |
| 2. TEN e risoluzione | `main.m` | `nomi`, `archi`, dati di pacchi, orari e finestre | `archi_temp.dat`; percorso, SOC, caricamenti e consegne a video; grafico del percorso |
| 3. Analisi | `lancia_sensitivita.m` | `Ampl_Main.mod`, `archi_temp.dat` | `analisi/out_sens_batteria.txt`, `analisi/out_pareto_pesi_*.txt` |
| 4. Grafici | `analisi/analisi.m` | file `out_*.txt` | figura con sensitività e frontiere dei punti non dominati |
| Scalabilità | `lancia_scalabilita.m` | `nomi`, `archi`, `Ampl_Main.mod` | file `scal_*.dat`, `aperture/rete_k.dat`, `out_scal_*.txt`; grafici di tempo e gap |

`main.m` non richiama `groundingMap.m`: si aspetta `nomi` e `archi` già nel workspace e si ferma con un errore esplicito se mancano. `lancia_scalabilita.m`, invece, esegue `groundingMap.m` da sé se le due variabili non ci sono.

## Grounding

Il grounding trasforma il modello astratto in un'istanza legata all'ambiente reale, in due passi.

### Grounding spaziale (`groundingMap.m`)

1. **Lettura dei nodi**: un'espressione regolare estrae identificativo, latitudine e longitudine di ogni `<node>` del file OSM.
2. **Pesi**: ogni segmento pesa la distanza geodetica in metri fra i suoi estremi sull'ellissoide WGS84.
3. **Semplificazione**: `simplify(graph(...),"min")` elimina cappi e segmenti doppi tenendo il più corto. Restano 578 segmenti.
4. **Aggancio delle entrate**: ogni entrata è associata al nodo più vicino della componente connessa principale, per non agganciare un edificio a un tratto isolato. Lo script avvisa se un aggancio supera i 30 m o se due entrate cadono sullo stesso nodo.
5. **Archi fisici**: per ogni coppia di entrate si calcola il cammino minimo e se ne ricava un arco per ciascun verso, con tre attributi:

   - tempo, in slot da 15 minuti: max(1, ⌈60 L_km / (v_f · 15)⌉);
   - energia, in Wh: max(1, ⌈L_km · ε_f⌉);
   - costo: intero casuale uniforme fra 20 e 60, uguale nei due versi, con seme fisso (`SEME_COSTI = 42`). È un segnaposto per un criterio economico da definire.

Tempo ed energia dipendono dalla fascia oraria, che rappresenta l'affollamento del campus:

| Fascia | Slot | Orario | Velocità | Consumo | Metri per slot |
|---|---|---|---|---|---|
| Mattina | 0–15 | 8:00–12:00 | 4 km/h | 45 Wh/km | 1 000 |
| Pomeriggio | 16–40 | 12:00–18:15 | 3 km/h | 40 Wh/km | 750 |
| Sera | 41–47 | 18:15–20:00 | 5 km/h | 50 Wh/km | 1 250 |

Le distanze nominali fra entrate vanno da 58 a 840 m (media circa 350 m), quindi quasi tutti gli archi durano uno slot. Lo script conta inoltre quanti cammini ottimi passano per ciascun nodo: il conteggio è usato come euristica per collocare le stazioni di ricarica.

### Grounding temporale (`main.m`)

- `NodiSpaceTime` crea il nodo (n, t) solo se lo slot t cade nell'orario di apertura del luogo n. Il deposito è aperto tutto il giorno; nell'istanza risultano 353 nodi su 1 008 possibili.
- `ArchiSpaceTime` crea:
  1. gli **archi di movimento** (u, t) → (v, t + τ), se entrambi i nodi esistono e l'arrivo cade entro lo slot 47. Durata ed energia sono quelle della fascia dello slot di partenza;
  2. gli **archi di attesa** (n, t) → (n, t + 1), con costo ed energia nulli.

Gli orari di apertura eliminano circa l'88% degli archi di movimento (ne restano 2 501 su 20 160).

Prima di scrivere il `.dat`, `main.m` verifica la coerenza dei dati: nomi unici, pesi dei pacchi entro la portata, orari dentro la griglia, archi che avanzano nel tempo, assenza di duplicati, energia per tratta entro il 40% della batteria, e che ogni cliente abbia almeno un arrivo possibile dopo l'apertura della sua finestra. Un cliente mai servibile blocca l'esecuzione; uno servibile solo in ritardo genera un avviso.

### Grounding robusto (Bertsimas e Sim)

È attivo per impostazione predefinita (`USA_ROBUSTO = true`) e usa `robustShortestPath`. Nel progetto è chiamato "stocastico", ma il metodo non usa distribuzioni di probabilità: è ottimizzazione robusta a incertezza limitata (*budgeted uncertainty*), del tutto deterministica.

- Ogni segmento e ha lunghezza nominale c_e e può allungarsi fino a c_e + d_e, con d_e = β c_e.
- Al più Γ segmenti possono peggiorare contemporaneamente (Γ = 0: caso nominale; Γ pari al numero di segmenti: caso peggiore assoluto).
- Il cammino robusto si ottiene risolvendo al più m + 1 cammini minimi nominali, uno per ogni soglia θ ∈ {d_e} ∪ {0}, con pesi c_e + max(d_e − θ, 0), e conservando quello che minimizza Γθ + lunghezza.
- La funzione restituisce il cammino, la lunghezza robusta `Lrob` e quella nominale `Lnom`.

L'effetto sulla TEN è limitato, perché l'arrotondamento allo slot da 15 minuti è già un margine ampio. La robustezza incide soprattutto nel pomeriggio, a 3 km/h.

## Convenzioni sui nomi

| Oggetto | Formato | Esempio |
|---|---|---|
| Nodo fisico | nome senza `:`, `_`, `@` | `N10` |
| Arco fisico | `NOME@NOME` | `N1@N10` |
| Nodo spazio-temporale in MATLAB | `NOME:SLOT` | `N10:12` |
| Nodo spazio-temporale in AMPL | `NOME_SLOT` | `N10_12` |
| Pacco | `P` + indice | `P7` |
| Pacco negli esperimenti di scalabilità | `<cliente>p` + indice | `N10p2` |

Il modello AMPL ricava luogo e slot dal nome del nodo dividendolo sul carattere `_`. Per questo i nomi dei luoghi non possono contenere separatori, e `main.m` lo verifica.

## Parametri di configurazione

| Parametro | File | Valore | Effetto |
|---|---|---|---|
| `ENTRATE` | `groundingMap.m` | 21 coppie lat/lon | luoghi serviti; la prima è il deposito |
| `velocita`, `consumoKm` | `groundingMap.m` | 4/3/5 km/h, 45/40/50 Wh/km | tempi ed energie per fascia |
| `costoRange`, `SEME_COSTI` | `groundingMap.m` | 20–60, 42 | costi casuali riproducibili |
| `USA_ROBUSTO`, `beta`, `Gamma` | `groundingMap.m` | `true`, 2,0, 10 | grounding robusto e suoi parametri |
| `SOLO_HIGHWAY`, `DIST_MAX_AGGANCIO` | `groundingMap.m` | `false`, 30 m | filtro delle way e soglia di avviso |
| `T_MAX` | `main.m` | 47 | ultimo slot della griglia |
| `CAP_BATTERIA`, `CAP_MAX_ROBOT`, `CONSUMO_PESO` | `main.m` | 1260 Wh, 10 kg, 0,003 Wh/kg | parametri del robot |
| `TASSO_RICARICA`, `PENALE_MANCATA`, `PENALE_DOMINANTE` | `main.m` | 1260, 100 000, 1 | ricarica completa in uno slot e penali |
| `pesiPacchi`, `pacco_destinatario`, `nodi_ricarica` | `main.m` | 19 pacchi, 8 clienti, `O`/`N11`/`N12` | istanza |
| `orario_apertura`, `timeWindow` | `main.m` | una riga per luogo | orari e finestre di consegna |
| `CPLEX_TIMELIMIT`, `CPLEX_MIPGAP` | `main.m` | 1000 s, 0,1% | criteri di arresto del solver |
| `w_costo` … `w_penale` | `Ampl_Main.mod` | 0,20 ciascuno | pesi dell'obiettivo |
| `SEED` | `lancia_scalabilita.m` | 1 | ordine casuale dei clienti (`rng(SEED)`, `randperm`) |
| `TW_INIZIO`, `TW_ORE_BASE` | `lancia_scalabilita.m` | slot 8, 1 h | finestra di consegna di base (10:00–11:00) |
| `APERTURA_COMUNE` | `lancia_scalabilita.m` | slot [8 24] | orario di apertura comune di partenza (10:00–14:00) |
| `GAP_STOP` | `lancia_scalabilita.m` | 0,05 | gap oltre il quale un esperimento si arresta (passato ai `.run` in `scal_param.dat`) |

Per il caso nominale basta impostare `USA_ROBUSTO = false` in `groundingMap.m`. Con Γ = 3 e β = 0,6 la soluzione coincide con quella nominale. Gli script di sensitività, Pareto e scalabilità impostano da sé i propri limiti di CPLEX nei `.run` (400–600 s).

## Risoluzione e lettura dei risultati

`main.m` carica modello e dati in una sessione AMPL, imposta CPLEX con limite di tempo e gap, e legge lo stato del solver. Con `solved` la soluzione è ottima entro il gap; con `limit` è mostrata con un avviso; negli altri casi lo script si ferma. I risultati comprendono:

- il percorso ordinato nel tempo, con ogni arco classificato come movimento, attesa o attesa con ricarica;
- i cinque termini dell'obiettivo in unità originali e il numero di pacchi consegnati;
- la SOC nei nodi visitati;
- i caricamenti al deposito (uno per uscita, che rende visibile il multi-trip);
- per ogni pacco: cliente, peso, slot di consegna, scadenza e ritardo.

## Analisi

Ogni file `.run` è autonomo: ricarica modello e dati, risolve in ciclo e scrive una riga per soluzione, con stato, gap e grandezze fisiche.

| Script | Cosa varia | Punti |
|---|---|:---:|
| `analisi_sens_batteria.run` | capacità della batteria: 50, 75, 100, 700, 1260 | 5 |
| `analisi_pareto_pesi_energia_penale.run` | peso energia e penale | 5 |
| `analisi_pareto_pesi_energia_ritardo.run` | peso energia e ritardo | 5 |
| `analisi_pareto_pesi_penale_ritardo.run` | peso penale e ritardo | 5 |
| `analisi_pareto_pesi_tempo_ritardo.run` | peso tempo operativo e ritardo | 5 |
| `analisi_pareto_pesi_energia_tempooperativo.run` | peso energia e tempo operativo | 5 |
| `scalabilita_clienti.run` | numero di clienti, 1 pacco ciascuno | fino all'arresto |
| `scalabilita_pacchi.run` | pacchi per cliente, con ⌊n/2⌋ clienti | fino all'arresto |
| `scalabilita_finestre.run` | larghezza della finestra di consegna, con ⌊n/2⌋ clienti | fino all'arresto |
| `scalabilita_apertura.run` | durata dell'orario di apertura, con ⌊n/2⌋ clienti | fino all'arresto |

### Frontiere di Pareto

Le frontiere usano il metodo della somma pesata: i due obiettivi in esame si dividono un peso complessivo di 0,4 e gli altri tre restano a 0,2. Ogni curva è quindi una sezione della frontiera del problema a cinque obiettivi, non la frontiera bi-obiettivo vera e propria. Il metodo trova solo le soluzioni supportate (sul bordo convesso) e può restituire soluzioni ripetute o solo debolmente efficienti quando uno dei due pesi è nullo; `analisi.m` elimina perciò duplicati e punti dominati. Ogni analisi richiede 5 risoluzioni, con un limite di 400 o 600 secondi ciascuna.

### Scalabilità

L'analisi misura come cresce il tempo di risoluzione facendo variare **un solo fattore alla volta**. È costruita su tre regole:

1. **Il modello non cambia.** `Ampl_Main.mod` è caricato così com'è; cambiano solo i dati. I parametri dello studio sono dichiarati negli script, non nel modello.
2. **Cicli e scrittura dei risultati stanno nei `.run`.** Ogni passo scrive subito una riga sul file di uscita, così i passi già completati restano salvati anche se la sessione si interrompe.
3. **MATLAB prepara i dati, controlla i risultati e collega gli esperimenti.**

Scenario di prova, uguale per tutti i passi:

- tutti i clienti hanno la stessa finestra di consegna (di base 10:00–11:00) e lo stesso orario di apertura (di base 10:00–14:00); il deposito resta aperto tutta la giornata;
- ogni pacco pesa quanto la capacità del robot, quindi ogni pacco richiede un viaggio dal deposito;
- i clienti sono scelti in ordine casuale fra le 20 entrate, con seme fisso e uguale per tutti gli esperimenti;
- ogni altro parametro è quello del modello.

Fasi di `lancia_scalabilita.m`:

1. **Configurazione e controlli**: verifica che la finestra di base cada dentro l'orizzonte e dentro l'orario di apertura comune.
2. **Rete di base**: la funzione locale `scriviRete` costruisce la TEN con `NodiSpaceTime` e `ArchiSpaceTime`; `scal_base.dat` completa lo scenario.
3. **Ordine dei clienti**: `randperm` con `rng(SEED)`; i parametri sono scritti in `scal_param.dat`.
4. **Esperimento clienti** (`scalabilita_clienti.run`).
5. **Verifica e scenario intermedio**: ricava il numero massimo n di clienti risolti e scrive in `scal_meta.dat` lo scenario con ⌊n/2⌋ clienti, punto di partenza degli altri esperimenti.
6. **Passi dell'apertura**: l'orario comune si allarga di 1 h per passo, prima posticipando la chiusura fino alle 20:00 e poi anticipando l'apertura fino alle 8:00. Per ogni passo `scriviRete` produce `aperture/rete_k.dat`.
7. **Esperimenti pacchi, finestre e apertura**. L'ultimo è saltato se l'apertura comune copre già l'intera giornata.
8. **Riepilogo a video** ed esecuzione di `grafici_scalabilita.m`.

La funzione locale `eseguiRun` controlla che il file di uscita di ogni `.run` esista e sia stato aggiornato, così un `.run` fallito in silenzio non lascia nei grafici i risultati di un'esecuzione precedente.

Ogni passo di un `.run` si svolge in quattro fasi:

- **A. Dati del passo**: scrive `scenari/<passo>.dat`, cancella i dati precedenti con `resetdata` e carica i nuovi. Nell'esperimento apertura si sostituisce invece la rete, caricando `aperture/rete_k.dat`.
- **B. Risoluzione** con CPLEX (600 s, mipgap 1%). Prima di ogni solve la soluzione viene azzerata, perché partire da quella del passo precedente renderebbe i tempi non confrontabili.
- **C. Registrazione** di una riga in `out_scal_*.txt`.
- **D. Arresto** se a fine solve il gap è ≥ `GAP_STOP` o non c'è soluzione.

Negli esperimenti pacchi, finestre e apertura la prima riga è la soluzione dello scenario intermedio, copiata da `scal_meta.dat` (colonna `origine` = 1), per non risolverla una seconda volta.

Colonne dei file `out_scal_*.txt`:

| Colonne | Significato |
|---|---|
| `n_clienti`, `pacchi_per_cliente`, `n_pacchi` | dimensione dello scenario |
| `tw_inizio`, `tw_fine`, `tw_ore` | finestra di consegna comune (slot e ore) |
| `stato`, `solve_result_num` | 0 ottimo entro il mipgap, 1 limite di tempo con soluzione, 2 non ammissibile, 3 nessuna soluzione; codice restituito da AMPL |
| `gap`, `secondi` | gap relativo e tempo di soluzione |
| `nvars`, `ncons` | variabili e vincoli del problema generato |
| `consegnati`, `non_consegnati`, `ritardo`, `obiettivo`, `soc_min` | grandezze della soluzione |
| `origine` | 0 se risolto nel passo, 1 se copiato dall'esperimento clienti |
| `ap_inizio`, `ap_fine`, `ap_ore` | solo esperimento apertura: orario di apertura comune |

## Dimensione del modello

Nell'istanza di riferimento (21 luoghi, 48 slot, 8 clienti, 19 pacchi) il MILP conta **59 873 variabili** (56 679 binarie) e **75 397 vincoli**. Le variabili di flusso dei pacchi `y` pesano per il 90% delle variabili; numero di pacchi e dimensione della rete determinano la taglia del modello, che cresce come O(N²T|P|).

## AMPL_HOME

Correggere negli script eseguiti la variabile AMPL_HOME con la propria AMPL_HOME dopo aver effettuato il corretto setup del tool.
