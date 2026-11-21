Dungeon Adventure — Documentazione di Progetto

Dungeon Adventure è un gioco di ruolo esplorativo point-and-click ambientato in un antico tempio dimenticato, sviluppato in Java 25 con interfaccia grafica JavaFX e salvataggio su file JSON.

In questa prima release il giocatore interpreta un esploratore dotato di identità e ruolo (Player, PlayerRole), impegnato ad attraversare 5 sale interconnesse. Durante la spedizione il personaggio esamina gli ambienti, raccoglie reperti nel proprio inventario (Inventory, Item) e risolve enigmi logici (Puzzle tramite l'interfaccia RoomChallenge), fino alla prova finale con l'Ankh che, tramite la logica coordinata da GameManager, assegna un grado finale in base ai reperti recuperati.


Funzionalità implementate:

 -Pagina iniziale e personalizzazione del nome: Permette di inserire il nome del proprio avventuriero (utilizzando "Esploratore" come valore predefinito se il campo viene lasciato vuoto), avviare una nuova partita, caricare una partita salvata (partita.json) o chiudere l'applicazione.

 -Esplorazione di 5 stanze interattive: Navigazione sequenziale tra cinque sale del tempio (Ingresso del tempio, Sala delle iscrizioni, Camera degli enigmi, Camera segreta blu, Corridoio del santuario) con possibilità di tornare indietro nelle stanze già visitate.

 -Sistema di hotspot grafici: Ogni stanza contiene punti interattivi suddivisi in:
   - Oggetti raccoglibili con alone luminoso;
   - Dettagli dell'ambiente con zoom sulla porzione di immagine esaminata;

-Inventario a 10 slot:Una barra in basso con 10 spazi; cliccando su un oggetto raccolto si può rivedere l'immagine e la descrizione.

-Enigmi con oggetti: Alcuni passaggi sono bloccati da indovinelli testuali (insensibili alle maiuscole/minuscole e con più risposte valide) che richiedono di aver prima raccolto specifici oggetti chiave (Tavoletta dei geroglifici e Scheggia del sigillo).

-Rituale finale e valutazione da archeologo: Nell'ultima stanza il giocatore attiva il sigillo inserendo l'Ankh nell'altare e riceve una schermata conclusiva personalizzata con il conteggio dei reperti recuperati (`X/10`) e un grado finale assegnato in base a quanto ha esplorato il tempio.

-Salvataggio e caricamento della partita: Possibilità di salvare i progressi nel file `partita.json` e riprendere la partita in un secondo momento, controllando che i dati nel file siano completi e validi.