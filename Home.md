# La strada non è casa

È un gioco di carte a scelte, scritto in JavaFX. Il giocatore è un ragazzo di strada nella città di Soddo (Etiopia) e a ogni turno un personaggio gli fa una richiesta, a cui risponde scegliendo una delle due opzioni. Ogni scelta modifica quattro parametri: _salute_, _istruzione_, _paura_ e _legame con la strada_. La partita finisce quando un parametro arriva al suo limite o quando le carte sono finite.

Il gioco contiene 15 carte di prova.

Il titolo e l'idea nascono dall'iniziativa "La strada non è casa" di _Mission estere dei cappuccini delle marche_, centro missionario che tra i vari progetti nella terra di missione dell'Etiopia, sostiene lo _Smiling children town_ di Soddo, centro di accoglienza e reintegrazione sociale per bambini di strada. Con questo modello di RPG, si ha la possibilità di poter sviluppare varie versioni del gioco che possano raccontare vari drammi che avvengono giornalmente in Africa, dal punto di vista di chi li vive.

## Avvio

Serve un JDK 25. Dalla cartella del progetto:

```
./gradlew run
```

JavaFX 21 e Gson li scarica Gradle.