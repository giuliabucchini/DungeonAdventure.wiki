Come sono organizzati i dati:

 - Game: raccoglie lo stato generale della partita, cioè il giocatore (Player), l'elenco ordinato delle 5 stanze (Room), il numero della stanza in cui ci si trova (currentRoomIndex) e se l'avventura è terminata (completed).

 - Room: conserva gli oggetti (Item) ancora presenti nella stanza e l'eventuale enigma (RoomChallenge) da risolvere.

 - Player: gestisce il proprio zaino (Inventory), dove vengono spostati gli oggetti man mano che vengono raccolti.

Salvataggio e caricamento su file (`partita.json`):
Per salvare i progressi su disco viene usata la libreria Gson, che trasforma i dati del gioco in formato JSON nel file partita.json. Invece di salvare direttamente le classi del domain il programma usa una classe di appoggio chiamata GameSaveData:

 - Salvataggio (GameManager -> GameSaver): raccoglie solo le informazioni essenziali della partita (nome del giocatore, numero della stanza attuale, nomi degli oggetti nello zaino, quali enigmi sono già stati risolti e se il finale è stato completato) e le scrive nel file partita.json.

 - Caricamento (GameLoader -> GameManager): legge il file partita.json, ricostruisce la partita partendo dalle 5 stanze iniziali, sposta nello zaino gli oggetti già raccolti e segna come risolti gli enigmi già superati.

 - Controlli di sicurezza al caricamento: prima di aprire la partita salvata, GameManager verifica che il file non sia vuoto o danneggiato, che il nome del giocatore sia presente, che il numero della stanza sia valido.  