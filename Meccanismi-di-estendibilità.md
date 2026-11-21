
Il codice è stato organizzato in modo da poter aggiungere nuovi contenuti o espandere le regole di gioco senza dover riscrivere le classi già esistenti.

 1. Predisposizione per classi di personaggio e sviluppi RPG
Nella versione attuale il gioco è concentrato sull'esplorazione, sulla raccolta dei reperti e sulla risoluzione degli enigmi, evitando di mostrare nella schermata barre della vita o punteggi che non avrebbero avuto un effetto reale sul gameplay, nel package domain sono però già pronte le basi per una futura espansione RPG:

 - Statistiche e progressione del personaggio (Player e GameSaveData):la classe Player gestisce già salute (hp, maxHp), attributi (strength, wisdom), esperienza (xp) e livello (level), insieme ai metodi per subire danni, curarsi e salire di livello (takeDamage, heal, addXp, increaseStrength, increaseWisdom, increaseMaxHp, restoreStats). Anche GameSaveData include già i relativi campi per salvare questi dati nel file JSON: per attivarli basterà collegarli agli eventi in GameManager e mostrarli nell'interfaccia di GameScreen.

 - Ruoli del personaggio (PlayerRole): l'enum PlayerRole definisce già tre classi giocabili — ESPLORATORE, GUARDIANO e ARCHEOLOGO — ciascuna con parametri e bonus diversi. In uno sviluppo successivo basterà aggiungere la scelta del ruolo nel menu iniziale (GameWindow), avviare la partita con il costruttore già predisposto Game(playerName, role, rooms) e diversificare indizi o bonus nelle stanze in base alla classe scelta.
 - Prove basate sulle abilità (SkillChallenge): oltre agli indovinelli testuali (Puzzle), nel codice esiste già SkillChallenge (che implementa RoomChallenge), pensata per aggiungere ostacoli superabili grazie alle statistiche del personaggio oppure usando un oggetto specifico dello zaino.
 - Oggetti utilizzabili (Item.EffectType): la classe Item prevede già effetti consumabili (HEAL, BOOST_STRENGTH, BOOST_WISDOM, BOOST_MAX_HP), attivabili aggiungendo un pulsante "Usa" quando si clicca su un oggetto nell'inventario (InspectionManager).

2. Aggiunta di nuove stanze, enigmi e oggetti:
  - Nuove stanze: basta aggiungere una nuova Room in GameManager, collegare la sua immagine di sfondo in GameImageFactory e inserire i relativi punti cliccabili in HotspotRoomBuilder.
 - Nuovi tipi di enigmi: poiché ogni Room usa l'interfaccia RoomChallenge e non direttamente la classe Puzzle, è possibile creare nuove tipologie di sfide (ad esempio combinazioni o sequenze) implementando l'interfaccia senza modificare Room o Game.
 - Nuovi oggetti: è sufficiente creare un nuovo Item in GameManager e associare il suo nome alla rispettiva icona in GameImageFactory.

3. Riutilizzo della logica su altre piattaforme
I package domain, application e persistence non contengono alcun riferimento a JavaFX: tutte le azioni passano attraverso GameManager. Questo permetterebbe di sostituire soltanto il package presentation per creare, ad esempio, un'interfaccia Web o Mobile mantenendo intatta tutta la logica del gioco e il salvataggio JSON.