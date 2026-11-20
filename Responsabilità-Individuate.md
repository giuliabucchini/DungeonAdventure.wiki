
Per tenere il codice ordinato e facile da gestire, ho diviso il progetto in cinque compiti principali, distribuiti nei quattro package del programma (`domain`, `application`, `persistence` e `presentation`):

1. Dati e regole del gioco (domain):
   Rappresentare gli elementi base dell'avventura (partita, giocatore, inventario, stanze, oggetti ed enigmi) e le regole principali (come verificare se la risposta a un indovinello è corretta o tenere traccia delle sfide già risolte), senza mescolare nulla con la grafica o con i file di salvataggio.

2. Gestione della partita (application):
   Coordinare tutte le azioni del giocatore (creare una nuova partita, raccogliere oggetti, verificare se si ha l'oggetto richiesto per un enigma, passare da una stanza all'altra, attivare il finale e calcolare la valutazione finale).

3. Salvataggio e caricamento (persistence):
   Scrivere e rileggere i progressi della partita su file JSON tramite un oggetto di appoggio (GameSaveData), controllando che il file non sia vuoto o modificato in modo errato prima di ripristinare la partita.

4. Interfaccia grafica e interazione (presentation):
   Gestire la finestra JavaFX, il menu iniziale, la visualizzazione delle stanze, i punti cliccabili, le finestre di ispezione e la barra dell'inventario, lasciando alla logica applicativa il compito di modificare lo stato del gioco.

5. Immagini e stile grafico (presentation):
   Tenere separato il caricamento delle immagini delle stanze e degli oggetti (con gestione dei casi in cui un'immagine manchi) e lo stile dei pulsanti e delle etichette dal resto della schermata.