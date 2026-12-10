# Football Transfer Market – Data Preparation

## Descrizione del progetto

Il presente notebook documenta la prima fase del progetto di tesi dedicato all'analisi del mercato dei trasferimenti calcistici attraverso la costruzione di un grafo temporale eterogeneo.

L'obiettivo di questa fase è acquisire, analizzare e preparare i dati Transfermarkt, definendo una base informativa coerente da utilizzare nelle successive fasi di costruzione del grafo e di analisi.

## Fonte dei dati

Il dataset principale utilizzato è:

- **Football Data from Transfermarkt**
- Autore: David Cariboo (`dcariboo`)
- Piattaforma: Kaggle
- Versione utilizzata: 679
- Link: https://www.kaggle.com/datasets/davidcariboo/player-scores/versions/679

La versione è indicata per rendere identificabile la fonte utilizzata nell'analisi.

Il notebook utilizza le informazioni relative a trasferimenti, calciatori, società, valutazioni di mercato, presenze e partite.

## Contenuto del notebook

Le elaborazioni sono organizzate nelle seguenti fasi:

1. **Setup e acquisizione:** configurazione dell'ambiente e caricamento dei dati.
2. **Pulizia dei trasferimenti:** controllo e normalizzazione delle informazioni originali.
3. **Definizione del perimetro Top-5:** identificazione delle operazioni che coinvolgono almeno una società appartenente ai cinque principali campionati europei.
4. **Classificazione dei ruoli:** normalizzazione delle posizioni dei calciatori.
5. **Analisi descrittiva:** analisi dei volumi di trasferimento, dei corrispettivi, dei flussi tra campionati e delle caratteristiche dei calciatori.
6. **Controlli di qualità e validazione:** verifiche strutturali, controlli di copertura e validazione manuale del riconoscimento dei prestiti.
7. **Esportazione:** salvataggio delle tabelle e delle strutture dati prodotte per le fasi successive.

## Input necessari

Per eseguire il notebook sono necessari:

- Il dataset Transfermarkt indicato nella sezione precedente.
- Il CSV contenente le etichette manuali utilizzate per la validazione della classificazione dei prestiti.

Il secondo file è un supporto specifico alla procedura di validazione e non fa parte del dataset originale Transfermarkt.

## Ambiente di esecuzione

Il notebook è stato sviluppato nell'ambiente Kaggle Notebooks.

Per riprodurre le elaborazioni su Kaggle è necessario:

1. Accedere alla piattaforma con un account personale.
2. Aprire una copia del notebook.
3. Collegare gli input indicati nella sezione precedente tramite il pannello **Add Input**.
4. Verificare che i percorsi dei file corrispondano a quelli utilizzati nel codice.
5. Eseguire le celle nell'ordine in cui sono presentate.

Le celle contengono commenti e spiegazioni relativi alle principali scelte metodologiche e ai controlli effettuati.

## Nota sull'ambito

Questo notebook riguarda esclusivamente la preparazione e l'analisi dei dati Transfermarkt (Fase 0).

L'integrazione con i dati sulle prestazioni dei calciatori provenienti da Understat e la successiva costruzione del grafo temporale sono sviluppate nelle fasi successive del progetto.