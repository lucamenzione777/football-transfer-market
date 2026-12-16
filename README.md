# Football Transfer Market – Data Preparation

## Descrizione del progetto

Il presente progetto documenta le attività di acquisizione, integrazione, analisi e preparazione dei dati per una tesi dedicata allo studio del mercato dei trasferimenti calcistici attraverso la costruzione di una rappresentazione temporale eterogenea.

L'obiettivo è costruire una base informativa coerente a partire da diverse fonti, integrando le informazioni relative ai trasferimenti e alle caratteristiche dei calciatori con i dati sulle loro prestazioni sportive.

La preparazione dei dati è organizzata in due fasi principali: la prima riguarda l'acquisizione e la pulizia dei dati Transfermarkt, mentre la seconda integra le informazioni sulle prestazioni provenienti da Understat.

## Fonti dei dati

### Transfermarkt

- **Dataset:** Football Data from Transfermarkt
- **Autore:** David Cariboo (`dcariboo`)
- **Piattaforma:** Kaggle
- **Versione utilizzata:** 679
- **Link:** https://www.kaggle.com/datasets/davidcariboo/player-scores/versions/679

La versione è indicata per rendere identificabile la fonte utilizzata nell'analisi.

Il dataset contiene informazioni relative a trasferimenti, calciatori, società, valutazioni di mercato, presenze e partite.

### Understat

- **Dataset:** Soccer Data of Teams, Players and Shots (2018–2023)
- **Autore:** `arkadiuszkaros`
- **Piattaforma:** Kaggle
- **Link:** https://www.kaggle.com/datasets/arkadiuszkaros/soccer-data-of-teams-players-and-shots-2018-2023

La fonte viene utilizzata per integrare le informazioni Transfermarkt con le statistiche relative alle prestazioni sportive dei calciatori. Il periodo effettivamente utilizzato nella pipeline è 2018–2022.

## Contenuto del notebook Phase 0

Le elaborazioni sono organizzate nelle seguenti fasi:

1. **Setup e acquisizione:** configurazione dell'ambiente e caricamento dei dati.
2. **Pulizia dei trasferimenti:** controllo e normalizzazione delle informazioni originali.
3. **Definizione del perimetro Top-5:** identificazione delle operazioni che coinvolgono almeno una società appartenente ai cinque principali campionati europei.
4. **Classificazione dei ruoli:** normalizzazione delle posizioni dei calciatori.
5. **Analisi descrittiva:** analisi dei volumi di trasferimento, dei corrispettivi, dei flussi tra campionati e delle caratteristiche dei calciatori.
6. **Controlli di qualità e validazione:** verifiche strutturali, controlli di copertura e validazione manuale del riconoscimento dei prestiti.
7. **Esportazione:** salvataggio delle tabelle e delle strutture dati prodotte per le fasi successive.

## Contenuto del notebook Phase 1

La seconda fase integra i dati Transfermarkt preparati nella Fase 0 con le informazioni sulle prestazioni sportive provenienti da Understat.

Le elaborazioni sono organizzate nelle seguenti fasi:

1. **Setup e caricamento degli input:** importazione della configurazione e dei dataset prodotti nella Fase 0, insieme ai dati Understat.
2. **Crosswalk delle squadre:** normalizzazione e abbinamento delle identificazioni delle società tra le due fonti.
3. **Crosswalk dei giocatori:** identificazione delle corrispondenze tra i calciatori Transfermarkt e Understat, attraverso procedure automatiche e decisioni manuali verificate.
4. **Costruzione delle prestazioni per giocatore-stagione:** aggregazione delle statistiche sportive e calcolo delle metriche per 90 minuti.
5. **Costruzione della tabella ibrida:** integrazione delle informazioni Transfermarkt e Understat a livello di giocatore e stagione, mantenendo distinti i casi di mancata osservazione e di mancato abbinamento.
6. **Costruzione degli eventi di trasferimento:** associazione delle informazioni sulle prestazioni precedenti e successive ai trasferimenti verso i cinque principali campionati europei.
7. **Controlli di integrità ed esportazione:** verifiche sulle corrispondenze tra le fonti, sulla coerenza delle tabelle e sulla qualità dei dati prodotti.

## Input necessari

### Phase 0

Per eseguire il notebook sono necessari:

- Il dataset Transfermarkt indicato nella sezione precedente.
- Il CSV contenente le etichette manuali utilizzate per la validazione della classificazione dei prestiti.

Il secondo file è un supporto specifico alla procedura di validazione e non fa parte del dataset originale Transfermarkt.

### Phase 1

Per eseguire il notebook sono necessari:

- I dataset e i file di configurazione esportati dalla Fase 0.
- I dati Understat provenienti dal dataset Kaggle indicato nella sezione precedente.
- I file di supporto necessari alle procedure di abbinamento e validazione delle identificazioni dei calciatori e delle squadre.

I file prodotti dalla Fase 0 costituiscono la base di ingresso della Fase 1.

## Ambiente di esecuzione

I notebook sono stati sviluppati nell'ambiente Kaggle Notebooks.

Per riprodurre le elaborazioni su Kaggle è necessario:

1. Accedere alla piattaforma con un account personale.
2. Aprire una copia del notebook.
3. Collegare gli input indicati nelle rispettive sezioni tramite il pannello **Add Input**.
4. Verificare che i percorsi dei file corrispondano a quelli utilizzati nel codice.
5. Per la Fase 1, rendere disponibili anche gli output prodotti dalla Fase 0.
6. Eseguire le celle nell'ordine in cui sono presentate.

Le celle contengono commenti e spiegazioni relativi alle principali scelte metodologiche e ai controlli effettuati.

## Nota sull'ambito

I notebook documentano le prime due fasi di preparazione e integrazione dei dati del progetto.

La Fase 0 riguarda la preparazione e l'analisi dei dati Transfermarkt. La Fase 1 integra tali informazioni con le statistiche sportive Understat e produce le tabelle utilizzate nelle successive analisi.

La progettazione della rappresentazione temporale eterogenea e le successive attività di modellazione sono sviluppate nelle fasi successive del progetto.
