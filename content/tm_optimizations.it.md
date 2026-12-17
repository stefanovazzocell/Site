+++
title = "Turing Machine - Ottimizzazioni in Go"
slug = "tm_optimizations"
date = 2025-01-29
description = "Un percorso di ottimizzazione in Go per un progetto personale ispirato al gioco da tavolo 'Turing Machine'"
+++

Di recente ho pubblicato un nuovo progetto personale chiamato [Turing Machine](https://github.com/stefanovazzocell/TuringMachine):
un risolutore, generatore di enigmi e companion app per l'omonimo gioco da tavolo
edito da [Scorpion Masque](https://www.scorpionmasque.com).

In questo articolo racconto come ho ottimizzato gli algoritmi principali del progetto,
portando il tempo di esecuzione da diversi minuti a <5 secondi.

<!-- more -->

## Turing Machine

Qualche tempo fa mi è stato regalato il gioco da tavolo [Turing Machine](https://www.scorpionmasque.com/en/turingmachine),
che ho trovato originale e divertentissimo. Forse non avrei dovuto stupirmi, visto che è
di Scorpion Masque, gli stessi di altri giochi che ho già in libreria e adoro, come [Decrypto](https://www.scorpionmasque.com/en/decrypto)
e [Sky Team](https://www.scorpionmasque.com/en/sky-team).

Turing Machine è un gioco di deduzione in cui i giocatori fanno a gara per scoprire un
codice segreto di 3 cifre.
Per mettere alla prova le proprie ipotesi si usano delle "carte criterio" (per esempio,
"il numero blu rispetto a 1") e delle "carte verifica".
Ogni carta criterio è associata a diverse "leggi" (per esempio, "il numero blu è uguale a 1").
I giocatori scelgono una combinazione di criterio e legge (una "scelta") e verificano un codice
su quella combinazione. Il gioco restituisce un esito (corretto/sbagliato) che permette di
restringere il campo delle possibilità. Vince chi deduce per primo il codice esatto.

Dopo aver fatto un bel po' di partite, mi sono chiesto come l'avrei implementato via codice.
Non sono certo stato il primo ad avere questa idea:
su GitHub esistono già diversi progetti dedicati al gioco, tra cui
[risolutori](https://github.com/alexander-zibert/turing-machine-board-game-solver),
[generatori di enigmi](https://github.com/manurFR/turingmachine),
[companion app](https://github.com/zyle87/turing-machine-interactive-sheet)
e [altro ancora](https://github.com/ThomasdenH/turing-machine-ai).

## Portare il gioco in Go

Prima di arrivare alla versione attuale delle strutture dati ci sono voluti diversi tentativi.
Questo approccio iterativo mi ha aiutato a capire davvero a fondo le meccaniche del gioco
e a trovare il modo migliore di rappresentarle in codice.

Un `Code` è rappresentato come `uint16`: ci permette di lavorarci rapidamente e occupa
pochissima memoria; probabilmente basterebbe anche un `uint8`, ma alcuni metodi
diventerebbero meno immediati.
Quando invece dobbiamo operare su più `Code` insieme usiamo una `CodeMask`, che
(in modo simile alla [struct `uint128` di `net/netip`](https://go.dev/src/net/netip/uint128.go))
sfrutta due `uint64` per rappresentare un insieme di codici, consentendoci di fare
operazioni di `and`, controllare se l'insieme è vuoto, contare gli elementi e altro ancora
in modo rapidissimo.
L'idea alla base della bitmask è semplice: abbiamo 3 cifre, ciascuna con 5 valori possibili,
quindi 125 codici in totale; assegnando a ogni codice un indice da `0` (per `111`) a `124`
(per `555`), possiamo leggere o impostare il bit corrispondente nella nostra `CodeMask`
(che, di nuovo, si può vedere come un `uint128`), ottenendo una rappresentazione
molto efficiente di un insieme di codici.
```go
// A code represents a 3-digit number where each digit is in the range [1,5].
// It's represented as 3 groups of 3 bits (i.e. 9 bits) each representing one
// of the numbers.
type Code uint16

// A code mask represents one or more Code(s)
type CodeMask struct {
	hi uint64
	lo uint64
}
```

Un `Game` è rappresentato da un array di 6 `Choice`, dove ciascuna `Choice` indica una
specifica combinazione di `Criteria` + `Law`.
```go
// A choice is a combination of a criteria card and an associated law.
// Choice maps are automatically populated on init.
type Choice uint8

// A game can be distilled to the choices of criteria+laws in order from the
// lowest to the highest.
// A game is always read from the lowest to the highest index of Choice and the
// first blank choice (if any) is the last considered.
type Game [MaxNumberOfChoicesPerGame]Choice
```
Rappresentare una partita in questo modo garantisce una dimensione sempre fissa ed evita
allocazioni di memoria mentre lavoriamo sulla struttura. Ogni scelta corrisponde a una
specifica coppia `Criteria` + `Law`, e una stessa `Law` può applicarsi a più `Criteria`.

Anche se usati quasi esclusivamente in fase di inizializzazione o nei test, abbiamo poi
le rappresentazioni di `Criteria` e `Law`.
L'unico dettaglio rilevante è che la funzione di una legge è espressa tramite una `CodeMask`,
calcolata all'avvio.
```go
// A criteria represents a criteria card
type Criteria struct {
	Id          uint8
	Description string
	Laws        []*Law
}

// A law represents a function in this game such as "all digits are odd"
type Law struct {
	Description      string
	Mask             CodeMask
	VerificationCard VerificationCard
	Id               uint8
}
```

Infine ci sono alcuni tipi di supporto: `State`, usato durante la generazione delle partite,
`Difficulty` per la difficoltà e `VerificationCard`, che collega la maggior parte delle
leggi alla rispettiva carta verifica del gioco.
```go
// A state is a Game that is in progress with helpers to quickly process moves
type State struct {
	mask CodeMask
	Game Game
}

// The difficulty of a game
type Difficulty uint8

// A verification card
type VerificationCard int8
```

## Trovare tutte le partite possibili

Gli autori del gioco hanno probabilmente già fatto il lavoro di calcolare tutte le
soluzioni possibili quando hanno messo in piedi [turingmachine.info](https://turingmachine.info/),
il sito ufficiale con le sfide giornaliere; ora però tocca alla mia libreria fare lo stesso!

### Un gioco di ottimizzazione

Ho messo insieme abbastanza in fretta la logica per generare tutte le soluzioni del gioco,
ordinarle e salvarle su disco.
Ho cercato di partire già con il piede giusto:
- Usando subito le goroutine di Go durante la generazione
- Evitando di generare tutte le combinazioni possibili di `Choice` per una partita[*](#note) (179^6),
e generando invece direttamente la "prossima soluzione valida"[**](#note), così da saltare
buona parte dello spazio di ricerca.

Quanto ci metteva sul mio portatile (_Dell XPS con i7-10750H_)?

| Generazione | Ordinamento | Salvataggio |
|:-----------:|:-----------:|:-----------:|
| 10+ minuti  |     ~5s     |   >1 min    |

### Ottimizzare la generazione

Poco sopra ho accennato al fatto che la struct `Law` contiene una `Mask` (di tipo `CodeMask`)
per rappresentare la funzione descritta dalla legge. Nelle prime versioni conteneva invece
la funzione vera e propria: `fn func (code Code) bool`. Invocare quella funzione per ogni
singolo controllo, invece di fare un lookup in una `CodeMask`, era lento.
Solo questo cambio ha portato la generazione a **~1 minuto**, un bel passo avanti.

Un'altra grossa fetta di tempo se ne andava in lookup su mappe (per esempio per passare da una
`Choice` alla corrispondente `CodeMask` o `Law`).
Le mappe in Go sono veloci, ma fare l'hash della chiave ogni volta ha comunque un costo.
Guardando i profili CPU mi sono accorto che quel costo pesava parecchio e ho sostituito
gran parte delle mappe con lookup su array. Avendo un numero fisso di scelte valide (179)
e usando un `uint8` per `Choice`, la cosa era del tutto fattibile.
Con questa modifica il tempo di generazione è crollato a **~6 secondi**.

![Un flame graph del profilo CPU che mostra molto tempo speso ad acquisire un lock per salvare le soluzioni](/images/tm_optimizations/solver_mutex.png)
![Un flame graph del profilo CPU che mostra meno tempo speso nel salvataggio delle soluzioni](/images/tm_optimizations/solver_atomic.png)

Fino a quel punto le varie goroutine che generavano le partite condividevano un'unica slice
per i risultati. Ho provato qualche trucco, come passare da un `Mutex` a una slice pre-allocata
con un contatore atomico per ottenere l'indice in cui scrivere la partita successiva (sopra
si vedono i profili CPU di queste due soluzioni)... ma alla fine la scelta migliore si è
rivelata dare a ogni goroutine una propria slice dedicata, per poi unirle durante la fase
di ordinamento.
Questo ha ridotto il tempo di generazione a **~5 secondi**.

Nota: tra questa ottimizzazione e la successiva ho introdotto una modifica lato ordinamento
che ha leggermente peggiorato il tempo di generazione a favore di un miglioramento complessivo;
ne parlo nella sezione dedicata all'ordinamento.

![Un flame graph del profilo CPU che mostra molto tempo speso nella funzione "HasRedundant"](/images/tm_optimizations/merge_sort.png)

Un ultimo intervento, sempre guidato dal profilo CPU, ha riguardato la funzione
`(state State) HasRedundant() bool`, che verifica se una partita contiene una carta ridondante
(e va quindi scartata). Prima la funzione aveva un ciclo che azzerava (cioè rimuoveva) una
scelta alla volta e confrontava la bitmask risultante con quella della partita originale.
Ho riscritto `HasRedundant()` facendo loop unrolling e caricando subito le bitmask delle
singole carte in variabili locali, così da poter eseguire le varie operazioni di AND in
rapida sequenza senza continui lookup su array.
Con quest'ultima modifica siamo scesi a **~2,9 secondi** per generare circa 20 milioni di
partite valide e distinte.

![Un flame graph del profilo CPU in Go](/images/tm_optimizations/end.png)

### Ottimizzare l'ordinamento

Il passo successivo è stato l'ordinamento. Qui c'è meno margine di manovra: `slices.Sort()`
va già molto forte, probabilmente meglio di qualsiasi implementazione custom che potrei
scrivere per una slice di partite così grande.
Però mi dava fastidio poter generare le partite in parallelo ma non poter fare lo stesso
per l'ordinamento... o forse sì?
Ho modificato l'ordinamento facendo in modo che ogni goroutine ordini la propria slice di
partite prima di restituirla per l'aggregazione; in questo modo ci ritroviamo con una slice
di slice già ordinate (`[][]Game`, dove ogni `[]Game` è ordinata). A quel punto basta fare
qualcosa di molto simile a un merge sort per fonderle tutte in un'unica slice ordinata.
Ho scritto una funzione di merge per unire due slice ordinate e, sacrificando qualcosina
in fase di generazione, ho ottenuto un guadagno netto portando l'ordinamento a **~1,5 secondi**.

### Ottimizzare il salvataggio

Le prestazioni in scrittura dipendono inevitabilmente dalla velocità del disco, ma questo
non significa che non ci siano enormi margini di miglioramento!
Con generazione e ordinamento sotto i 10 secondi, non era accettabile che il salvataggio
su SSD impiegasse più di un minuto.
Guardando il codice il problema era evidente: veniva scritta su disco una singola partita
(6 byte) alla volta, quando serviva semplicemente un buffer di qualche migliaio di byte
da scaricare su disco in blocco.
Scrivere prima su un buffer ha dato una bella accelerata, portando l'intero salvataggio
(scrittura, flush e chiusura del file inclusi) a **~200 ms**.

### Fine del viaggio

Mettendo insieme tutte le ottimizzazioni viste sopra (più qualche altro piccolo ritocco
che non ho citato), i tempi si sono ridotti drasticamente:

|         | Generazione  | Ordinamento  | Salvataggio |   **Totale**   |
|---------|:------------:|:------------:|:-----------:|:--------------:|
| _prima_ |  10+ minuti  |  ~5 secondi  |  >1 minuto  |   **minuti**   |
| _dopo_  | ~2,9 secondi | ~1,5 secondi |   ~200 ms   | **<5 secondi** |

Non credo che spingerò le ottimizzazioni oltre: gira già velocissimo e qualunque ulteriore
intervento rischierebbe di sporcare il codice più di quanto abbia già fatto finora. Sono
davvero soddisfatto di quanto siano rapide ed efficienti tutte le funzioni critiche.

## Due parole sugli LLM

Piccola parentesi sui Large Language Model...

Anche se ho giocato un po' con qualche LLM per generare codice e scambiare idee, alla fine
nel progetto non c'è una sola riga scritta da loro, e le poche idee non originali che mi sono
tornate utili le ho trovate su vecchi thread nei forum.

Mi sarebbe piaciuto avere un completamento automatico su singola riga un po' più furbo
(simile a quello che uso al lavoro), ma avrei voluto farlo girare in locale e sul mio
portatile generava codice più lentamente di quanto io riuscissi a scriverlo a mano.

Ho invece usato qualche strumento basato su LLM come supporto alla scrittura di questo
articolo, per avere un parere critico e riformulare alcuni passaggi.

## Impacchettare il tutto

Per esplorare le varie soluzioni ho anche realizzato una semplice API e una web app
di supporto... il tutto ha sofferto di parecchio scope creep e mi sono fermato un passo
prima di implementare il multiplayer completo, quando il progetto ha iniziato a sembrare
più un lavoro che un divertimento.
Inoltre non volevo creare un clone online completo del gioco: mi bastava una companion app
dinamica e piacevole da usare.

![Uno screenshot della web app](/images/tm_optimizations/wide.webp)

Già che stiamo parlando di ottimizzazioni, vale la pena notare che l'API decide in base ai
parametri se pescare dal database delle partite pre-generate o generarne una casuale al volo,
perché a seconda dei casi una strada è più veloce dell'altra. Il motivo è che cercare nel DB
conviene solo se si riesce a trovare una partita compatibile con i requisiti in pochi accessi;
quando invece servirebbero troppe letture da disco, generare una partita casuale[***](#note)
da zero (grazie a tutte le ottimizzazioni viste sopra) risulta più rapido.
Vale sempre la vecchia regola: leggere o scrivere in memoria o su disco costa [ordini di grandezza](https://colin-scott.github.io/personal_website/research/interactive_latency.html)
in più rispetto a una singola operazione di calcolo.

## Conclusioni

Questo progetto è stato un gran bel tuffo nelle tecniche di ottimizzazione in Go.
Partendo da un'implementazione ingenua che impiegava diversi minuti per generare tutte le
soluzioni valide, ho individuato ed eliminato uno dopo l'altro i vari colli di bottiglia.
Tra profiling mirato, scelte di strutture dati come `CodeMask`, accorgimenti come il loop
unrolling e la scrittura bufferizzata su disco, fino ai miglioramenti algoritmici come la
generazione della "prossima soluzione valida" e il merge sort parallelo, il calo dei tempi
è stato netto.
Riuscire a generare, ordinare e salvare milioni di partite in meno di 5 secondi è la prova
concreta di quanto paghi un'ottimizzazione fatta con criterio.
Non sono mancate le sfide, dalla gestione della concorrenza ai dettagli a basso livello, ma
vedere guadagni di prestazioni del genere ripaga ampiamente lo sforzo.
Sono molto contento del risultato finale e spero che questo racconto torni utile ad altri
sviluppatori Go.
[Il progetto](https://github.com/stefanovazzocell/TuringMachine) è open source: contributi
e feedback sono sempre i benvenuti.

---

#### Note

_* Qui sto probabilmente glissando su una prima iterazione del risolutore che ci metteva ore,
perché non avevo ottimizzato bene il modo in cui sceglievamo la soluzione successiva, oltre
a tutti i bug incontrati e sistemati strada facendo._

_** Per farlo possiamo sfruttare alcune proprietà del gioco, come il fatto che una stessa
carta criterio può comparire in una partita una volta sola._

_*** In pratica: "prendi X scelte a caso e controlla se stanno in piedi insieme; riprova
finché non ci riesci"._
