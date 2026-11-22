Il gioco usa tre file JSON, che legge e scrive con la libreria Gson.

| File | Contenuto | Letto da | Scritto da |
|---|---|---|---|
| `src/main/resources/data/cards.json` | Il mazzo di carte | `CardLoader` | nessuno (si modifica a mano) |
| `saves/gameSave.json` | La partita salvata | `GameSaverReader` | `GameSaverReader` |
| `config/settings.json` | Le impostazioni | `SettingsLoaderSaver` | `SettingsLoaderSaver` |

Le cartelle `saves/` e `config/` vengono create al primo salvataggio nella cartella da cui si avvia il gioco, e git le ignora. Le impostazioni stanno in una cartella diversa da quella dei salvataggi, quindi "Cancella tutti i salvataggi" non le tocca.

## Le carte

Il file delle carte è una lista di personaggi. Per esempio:

```json
{
  "type": "with-effect",
  "name": "Suor Tsehay",
  "role": "suora",
  "quest": "Domani apriamo una classe al centro. Vuoi venire a imparare a leggere?",
  "left":  { "label": "Non ho tempo", "effects": { "education": -2 } },
  "right": { "label": "Ci vengo", "effects": { "health": 2, "education": 10, "fear": -3 } }
}
```

Il campo `type` vale `with-effect` oppure `no-effect`, e `NpcSerializerDeserializer` lo usa per creare la sottoclasse giusta di `Npc`. In `effects` ogni parametro (`health`, `education`, `fear`, `brotherhood`) ha la sua variazione di base, prima che venga applicata la difficoltà; basta indicare i parametri che cambiano. Nelle carte `no-effect` le scelte hanno solo il `label`.

I nomi in minuscolo del JSON corrispondono alle costanti di `ParameterType` e `Direction` grazie all'annotazione `@SerializedName`. Le carte vengono giocate nell'ordine in cui compaiono nel file.

## Il salvataggio della partita

In memoria la partita è un oggetto `Game`. Per salvarla, `GameContextSaveTranslator.translateFromGame` copia in un `GameContextSave` solo i dati che servono a ricostruirla:

```json
{
  "playerName": "Abebe",
  "parameters": {
    "values": { "BROTHERHOOD": 55, "FEAR": 46, "HEALTH": 48, "EDUCATION": 50 }
  },
  "doneNpcs": [ { "type": "with-effect", "name": "Abebe", "...": "..." } ]
  "npcsinOrder": [ {"type": "with-effect", "name": "Meron", "...": "..."} ]
}
```

Poi `GameSaverReader.saveGame` lo scrive in `saves/gameSave.json`, sovrascrivendo il salvataggio precedente: lo slot è uno solo. La partita viene salvata quando il giocatore preme "Salva partita" nel menu di pausa, oppure "Menù principale", che salva prima di uscire.

Per caricarla, `GameSaverReader.loadSavedGame` legge il file e `GameContextSaveTranslator.translateToGame` ricostruisce il `Game`:

1. ricarica tutte le carte da `cards.json`;
2. toglie quelle presenti in `doneNpcs`, confrontandole con `Npc.equals` (stesso nome, ruolo, richiesta e scelte);
3. crea un `Game` con le carte rimaste e quelle giocate, e imposta i parametri salvati.

Le carte ancora da giocare non vengono salvate, perché si ricavano dal file delle carte. Per questo un salvataggio resta valido anche dopo che si aggiungono carte nuove al mazzo.

Se il file manca o non si riesce a leggere, `loadSavedGame` restituisce `null` e il menu principale fa iniziare una nuova partita.

## Le impostazioni

`Settings` viene salvato così com'è:

```json
{ "difficulty": "HARD" }
```

`SettingsController` scrive il file ogni volta che il giocatore cambia la difficoltà, e `GameController` lo legge quando si apre la schermata di gioco per impostare la difficoltà della partita.