Il progetto segue il pattern Model-View-Controller, con un livello in più per la persistenza. Ogni livello ha il suo package:

| Package | Responsabilità |
|---|---|
| `model` | Stato e regole del gioco: il giocatore, i parametri, le carte, gli effetti delle scelte, la difficoltà, le condizioni di fine partita. Non dipende da JavaFX. |
| `view` | Costruisce le schermate JavaFX e gestisce il passaggio dall'una all'altra. Ogni view espone dei metodi `setOn...`, con cui il controller decide cosa fa ciascun pulsante. |
| `controller` | Collega view, model e persistenza. Riceve gli eventi della view, chiama il model, sceglie la schermata successiva e decide quando salvare o caricare. |
| `persistence` | Legge le carte dal file delle risorse e salva e carica in JSON la partita e le impostazioni. |

## Responsabilità individuate (elenco scritto con aiuto di ClaudeAI)

1. Gestire lo svolgimento della partita (applicare una scelta, controllare se la partita è finita, passare alla carta successiva): `Game`.
2. Rappresentare il giocatore e i suoi parametri, e modificarli: `User` e `Parameters`.
3. Definire i tipi di parametro e il valore limite di ciascuno: `ParameterType`.
4. Rappresentare una carta, cioè un personaggio con una richiesta e due scelte: `Npc`, le sue sottoclassi e `Choice`.
5. Calcolare l'effetto di una scelta in base alla difficoltà: `ChoiceEffectApplicator` e `Difficulty`.
6. Avvisare chi è interessato quando cambia lo stato della partita: l'interfaccia `GameObserver`, implementata da `GameScene` e `GameController`.
7. Mostrare le schermate e raccogliere l'input dell'utente: le classi `*Scene` e `*View` in `view`.
8. Creare ogni schermata insieme al suo controller: `Screen` e le sue sottoclassi.
9. Passare da una schermata all'altra: `ViewNavigator`.
10. Tradurre gli eventi dell'interfaccia in operazioni sul model e sulla persistenza: le classi in `controller`.
11. Caricare le carte: `CardLoader` e `NpcSerializerDeserializer`.
12. Salvare e caricare la partita: `GameContextSave`, `GameContextSaveTranslator`, `GameSaverReader`.
13. Salvare e caricare le impostazioni: `Settings` e `SettingsLoaderSaver`.

## Pattern usati

Il primo è Observer. `Game` tiene una lista di `GameObserver` e li avvisa quando cambiano i parametri, quando arriva una nuova carta e quando la partita finisce, così il model non ha bisogno di conoscere la view.

`Screen.createScreen` è un template method: fissa l'ordine dei passi per costruire una schermata (prima la view, poi il controller collegato a essa), e le sottoclassi implementano solo `createView` e `createController`.

Le view usano infine delle callback. Espongono campi `Runnable` o `Consumer` che il controller imposta, e quando l'utente preme un pulsante la view chiama la callback senza sapere cosa farà. (callback studiate con supporto di ClaudeAI)