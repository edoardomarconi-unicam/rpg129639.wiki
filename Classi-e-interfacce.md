Tutte le classi sono nel package `it.unicam.cs.mpgc.rpg129639`.

## Avvio

| Classe | Responsabilità |
|---|---|
| `App` | Punto di ingresso JavaFX. Crea la `Scene`, il `ViewNavigator` e apre il menu principale. Imposta la dimensione minima della finestra a 800×600. |

## model

| Classe / interfaccia | Responsabilità |
|---|---|
| `Game` | Contiene lo stato della partita: il giocatore, le carte ancora da giocare (`npcs`, la prima è quella corrente) e quelle già giocate (`doneNpcs`). Il metodo `choose` applica la scelta, avvisa gli observer, controlla le condizioni di fine partita e passa alla carta successiva. |
| `GameObserver` | Interfaccia per chi vuole essere avvisato degli eventi della partita: `parameterChanged`, `loadedNewCard`, `gameOver`. I metodi hanno un'implementazione vuota di default, quindi chi la implementa ridefinisce solo quelli che gli servono. |
| `Direction` | Enum con le due scelte possibili su una carta: `LEFT` e `RIGHT`. |

### model.players

| Classe | Responsabilità |
|---|---|
| `Player` | Classe astratta con i dati comuni a giocatore e personaggi: nome e ruolo. |
| `User` | Il giocatore. Ha i suoi `Parameters` e dei metodi che leggono i singoli valori, usati dalle barre della view. |
| `Npc` | Classe astratta per un personaggio, cioè una carta: oltre a nome e ruolo ha la richiesta (`quest`) e le due scelte `left` e `right`. Ridefinisce `equals` e `hashCode` per confrontare le carte in base al contenuto, che è quello che serve per ricostruire una partita salvata. |
| `NpcWithEffect` | Personaggio le cui scelte modificano i parametri del giocatore. |
| `NpcWithNoEffect` | Personaggio le cui scelte non hanno effetti. |
| `Parameters` | Mappa da `ParameterType` a valore intero. Inizializza tutti i parametri a 50 e somma gli effetti ricevuti con `changeParameters`. |

### model.card

| Classe | Responsabilità |
|---|---|
| `Choice` | Una delle due risposte di una carta: il testo del pulsante (`label`) e la mappa degli effetti sui parametri. La mappa è immutabile. |
| `ParameterType` | Enum dei quattro parametri. Per ciascuno conosce la descrizione, il valore limite e se si perde superandolo (paura, legame con la strada) o scendendo sotto (salute, istruzione). `lossValueReached` dice se un valore ha raggiunto il limite. |
| `ChoiceEffectApplicator` | Moltiplica gli effetti della scelta per la difficoltà attuale e li applica al giocatore. Restituisce `false` se la carta non ha effetti. |

### model.settings

| Classe | Responsabilità |
|---|---|
| `Difficulty` | Enum dei livelli di difficoltà (Facile ×1, Normale ×2, Difficile ×3). `apply` moltiplica un effetto per il fattore e lo arrotonda. |
| `Settings` | Impostazioni del gioco. Per ora c'è solo la difficoltà, che di default è `NORMAL`. |

## view

| Classe | Responsabilità |
|---|---|
| `Screen<K>` | Classe astratta che costruisce una schermata: `createScreen` crea la view con `createView` e poi il controller con `createController`. Ogni schermata ha una sottoclasse. |
| `ViewNavigator` | Cambia la schermata mostrata (`NavigateTo`) e torna alla precedente (`goBack`). Ricorda una sola schermata precedente. |
| `MainMenuScreen`, `MainMenuScene` | Menu principale. |
| `PlayerDataInputScreen`, `PlayerDataInputScene` | Inserimento del nome del giocatore. |
| `GameScreen`, `GameScene` | Schermata di gioco. `GameScene` implementa `GameObserver` per aggiornare le barre e la carta quando il model lo avvisa. Contiene anche il menu di pausa, che si apre con ☰ o Esc. |
| `PauseMenuScreen`, `PauseMenuView` | Menu di pausa, mostrato sopra la partita con uno sfondo semitrasparente. |
| `SettingsScreen`, `SettingsView` | Impostazioni. Chiede conferma prima di cancellare i salvataggi. |
| `GameOverScreen`, `GameOverScene` | Fine partita con il motivo della sconfitta. |

## controller

| Classe | Responsabilità |
|---|---|
| `MainMenuController` | Gestisce i pulsanti del menu principale. Per "Continua partita" carica il salvataggio e lo trasforma in un `Game`. |
| `PlayerDataInputController` | Crea un nuovo `Game` con il nome inserito e apre la schermata di gioco. |
| `GameController` | Imposta la difficoltà della partita, registra `GameScene` e se stesso come observer di `Game` e collega i due pulsanti di risposta a `Game.choose`. Quando riceve `gameOver` apre la schermata di fine partita. |
| `PauseMenuController` | Salva la partita, apre le impostazioni o torna al menu principale salvando prima. |
| `SettingsController` | Salva la difficoltà scelta, cancella i salvataggi e torna alla schermata precedente. |
| `GameOverController` | Riporta al menu principale. |

## persistence

| Classe | Responsabilità |
|---|---|
| `CardLoader` | Legge tutte le carte da `src/main/resources/data/cards.json`. |
| `NpcSerializerDeserializer` | Adapter Gson. In lettura usa il campo `type` del JSON per decidere se creare un `NpcWithEffect` o un `NpcWithNoEffect`, in scrittura lo aggiunge. |
| `GameContextSave` | Contiene i dati della partita da salvare: nome del giocatore, parametri, carte già giocate. |
| `GameContextSaveTranslator` | Converte un `Game` in un `GameContextSave` e viceversa. |
| `GameSaverReader` | Scrive, legge e cancella il salvataggio in `saves/gameSave.json`. |
| `SettingsLoaderSaver` | Scrive e legge le impostazioni in `config/settings.json`. Se il file manca o è illeggibile restituisce le impostazioni di default. |