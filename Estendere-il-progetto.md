## Aggiungere carte
Si aggiunge un oggetto in `src/main/resources/data/cards.json` con il formato descritto in [Dati e persistenza](Dati-e-persistenza), senza toccare il codice. I salvataggi esistenti restano validi, ma le carte nuove compaiono solo a partire dalla prossima nuova partita.

## Aggiungere un tipo di personaggio

1. Creare una sottoclasse di `Npc` in `model.players`.
2. In `NpcSerializerDeserializer`, scegliere una stringa per il campo `type` e aggiungere il caso corrispondente sia in `serialize` sia in `deserialize`.
3. Se il nuovo tipo si comporta in modo diverso quando viene scelto, gestirlo in `ChoiceEffectApplicator.application`.

## Aggiungere un parametro

1. Aggiungere una costante in `ParameterType` con descrizione, valore limite e direzione del limite, più l'annotazione `@SerializedName` con il nome da usare nel JSON. `Game.choose` controlla la fine della partita scorrendo tutti i parametri, quindi il controllo vale subito anche per quello nuovo.
2. Dare un valore iniziale al parametro nel costruttore di `Parameters`.
3. Aggiungere la barra in `GameScene.setTopBar` e il suo aggiornamento in `GameScene.progressBarsUpdate`.

## Aggiungere un livello di difficoltà

Basta una nuova costante in `Difficulty` con etichetta e moltiplicatore. La schermata delle impostazioni riempie la lista con `Difficulty.values()`, quindi il livello compare da solo.

## Aggiungere un'impostazione

Si aggiunge un campo in `Settings`, che Gson salva e carica in `config/settings.json` senza altro codice. Poi servono il controllo nella `SettingsView` e la sua azione nel `SettingsController`.

## Reagire agli eventi della partita

Una classe che deve sapere quando cambiano i parametri, quando arriva una nuova carta o quando la partita finisce implementa `GameObserver` e si registra con `game.addObserver(...)`. I metodi dell'interfaccia hanno un'implementazione vuota di default, quindi si ridefiniscono solo quelli che servono. In questo modo si possono aggiungere, per esempio, suoni o statistiche senza modificare `Game`.

## Aggiungere una schermata

1. Creare la view: una classe JavaFX (per esempio una sottoclasse di `StackPane`) con un metodo `setOn...` per ogni azione dell'utente.
2. Creare il controller, che riceve la view e il `ViewNavigator` nel costruttore e imposta le azioni.
3. Creare una sottoclasse di `Screen` che implementa `createView` e `createController`.
4. Per mostrarla, chiamare `viewNavigator.NavigateTo(new NuovaScreen())` da un controller.