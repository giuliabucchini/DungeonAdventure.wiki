Il progetto è strutturato nel package principale it.unicam.cs.mpgc.rpg125904, la classe Main avvia il programma aprendo la finestra di gioco (GameWindow), ed è diviso in quattro sottopackage per tenere separati i dati, la logica, il salvataggio e la grafica.

1. Package domain (gli elementi del gioco)
 - Game: rappresenta la partita in corso (giocatore, le 5 stanze, stanza attuale e stato finale).
 - Player: rappresenta il protagonista con nome, zaino (Inventory), ruolo (PlayerRole) e statistiche RPG pronte per sviluppi futuri.
 - PlayerRole (enum): elenca tre possibili ruoli (ESPLORATORE, GUARDIANO, ARCHEOLOGO) con caratteristiche diverse per eventuali espansioni.
 - Room: rappresenta una singola stanza con nome, descrizione, oggetti presenti ed eventuale enigma.
 - Item: rappresenta un oggetto del tempio con nome, descrizione.
 - Inventory: gestisce l'elenco degli oggetti raccolti nello zaino.
 - RoomChallenge (interfaccia): definisce una generica prova collegata a una stanza (titolo, descrizione, se è stata risolta e se blocca il passaggio).
 - Puzzle: implementa `RoomChallenge`; è un indovinello testuale che blocca il passaggio finché non si scrive la risposta giusta e si ha l'oggetto richiesto.
 - SkillChallenge: implementa `RoomChallenge`; è una prova alternativa basata sulle abilità del personaggio o sull'uso di un oggetto, pensata per future aggiunte RPG.

2. Package application (la logica del gioco)
 - GameManager: coordina tutto ciò che succede nella partita (crea le 5 stanze, gestisce raccolta oggetti, enigmi, cambi stanza, finale, grado da archeologo e dati per il salvataggio).
 
3.Package persistence (salvataggio e caricamento)
 - GameSaveData: contiene i dati della partita da salvare nel file JSON (nome, stanza attuale, oggetti nello zaino, enigmi risolti e stato finale).
 - GameSaver: scrive i dati di GameSaveData nel file partita.json usando Gson.
 - GameLoader: legge partita.json dal disco e ricrea l'oggetto GameSaveData tramite Gson.

4.Package presentation (interfaccia grafica JavaFX)
 - GameWindow: gestisce la finestra principale, la pagina iniziale con il nome del giocatore e apre la schermata di gioco.
 - GameScreen: costruisce e aggiorna la schermata di esplorazione (titolo gioco, nome stanza, nome dell'avventuriero e pulsante Menu (che apre un riquadro centrale per salvare la partita, tornare alla schermata iniziale o riprendere), immagine centrale, i 10 slot dell'inventario, messaggi e frecce).
 - HotspotManager: crea i punti luminosi cliccabili sopra la stanza e li riposiziona se si ridimensiona la finestra.
 - HotspotRoomBuilder: elenca quali punti cliccabili (oggetti, dettagli, enigmi e altare finale) compaiono in ciascuna delle 5 stanze.
 - InspectionManager: gestisce il riquadro centrale che si apre quando clicchi su un punto della stanza o su un oggetto nello zaino.
 - GameImageFactory: carica le immagini delle stanze e degli oggetti e le adatta allo schermo.
 - UiStyleFactory: raccoglie colori, font e metodi per creare pulsanti ed etichette con lo stesso stile in tutto il gioco.