**Contesto iniziale e obiettivo**

Ho iniziato il lavoro a inizio marzo 2026 con un obiettivo chiaro: trasformare l’idea di Moonlit Tales Scribe in un’app desktop localfirst per scrittura lunga, sicura, offline, con frontend Angular/Electron e backend Python/FastAPI, usando il filesystem come unica sorgente di verità e file JSON come formato di persistenza.refactoring\_devlog-4.docx+2\
Prima di scrivere codice ho fatto un brainstorming pesante con l’AI per definire l’architettura: struttura delle cartelle, formato dei file, flusso dei progetti, dei capitoli e delle schede, requisiti di integrità del dato, e il ruolo futuro dell’AI locale (Llama) come supporto ondemand, non sempre acceso.README.md+2

-----
**Prototipo 0.1 – 0.3.6: primi endpoint e Import DOCX**

**Scelta tech e persistenza**

All’inizio avevo conoscenze di base di Python e praticamente zero esperienza reale di backend in Python.
Ho scelto FastAPI perché era la soluzione più richiesta e, soprattutto, perché offriva già in un unico stack tutto quello che mi serviva (routing, modelli Pydantic, dipendenze, async, OpenAPI) senza dover incollare a mano librerie sparse e potenzialmente instabili.devlog\_scribe\_rework\_2026\_updated-2.docx+2

Per la persistenza non ho mai usato, né seriamente considerato, SQL o NoSQL: fin dall’inizio la scelta concreta è stata usare file JSON sul filesystem, per garantire portabilità, ispezionabilità e assenza di lockin per l’utente.refactoring\_devlog-4.docx+1\
L’idea era semplice: se un file esiste sul disco, esiste nel sistema; se non esiste sul disco, non esiste nel sistema, senza database di mapping che si possano sporcare.devlog\_scribe\_rework\_2026\_updated-2.docx+1

**Obiettivi funzionali del prototipo**

Nel blocco 0.1–0.3.x volevo costruire:

- un backend che non facesse perdere capitoli, con scrittura atomica e rotazione di backup.DevLog-3.docx+1
- un sistema di import “smart” da un unico DOCX a tanti capitoli separati in formato TipTap/ProseMirror JSON.DevLog-3.docx+1
- un primo set di endpoint async che non bloccassero il frontend.

**Persistenza, scrittura atomica e backup**

Per evitare la perdita di dati ho progettato da subito una scrittura su file temporaneo, con sostituzione dell’originale solo a scrittura completata, e una rotazione dei backup con schema semplice a tre copie per capitolo/progetto.refactoring\_devlog-4.docx+1\
L’idea era avere sempre almeno tre versioni recenti recuperabili, senza lasciare solo l’ultima scrittura, e ridurre al minimo il rischio di file troncati in caso di crash.refactoring\_devlog-4.docx+1

**Scelta dell’editor e modello ProseMirror**

Sul lato contenuto ho scelto TipTap come editor, quindi il formato di lavoro interno è stato fin da subito il JSON ProseMirror.devlog\_scribe\_rework\_2026\_updated-2.docx+1\
Questo mi ha imposto di modellare il documento come albero di nodi (documento, paragrafi, heading, testo, marks, ecc.) e di ragionare in termini di nodi, marks e contenuti annidati già nella fase di import DOCX.devlog\_scribe\_rework\_2026\_updated-2.docx+1

**Import DOCX – progettazione mia, codice AIdriven**

La parte più complessa del prototipo è stata l’import DOCX, progettata da me e implementata in codice principalmente dall’AI per ragioni di precisione, non di logica.DevLog-3.docx+1

Ho impostato così:

- Ho studiato lo schema ProseMirror e deciso di rappresentarlo con modelli Pydantic, scomponendo il documento in singoli componenti (nodi principali, text node, marks, ecc.).devlog\_scribe\_rework\_2026\_updated-2.docx+1
- Ho analizzato la struttura XML del DOCX e i tag usati dalla libreria pythondocx, definendo il flusso di parsing “bottomup”: prima marks e stile, poi testo, poi paragrafi, poi contenuto del capitolo, fino al documento.
- Ho scelto di usare i titoli Heading 1 come separatori dei capitoli: quando il parser incontrava un nuovo Heading 1, chiudeva il capitolo corrente e ne apriva uno nuovo.

A quel punto ho fatto scrivere all’AI il codice vero e proprio, perché:

- era più rapida e meticolosa nel mantenere la corretta indentazione e nel seguire alla lettera il flusso che avevo definito,
- conosceva a memoria i tag XML e le API della libreria DOCX, mentre io avrei perso molto tempo a rincorrere i dettagli.devlog\_scribe\_rework\_2026\_updated-2.docx+1

La logica però l’ho dettata io: come costruire il JSON ProseMirror in modo bottomup, come combinare marks e nodi padre, quando salvare un capitolo e quando iniziarne un altro, e perché farlo così.
Una volta ottenuto il codice, l’ho testato, ritestato e rifinito a mano, correggendo i dettagli fino ad avere un import coerente con il modello TipTap.devlog\_scribe\_rework\_2026\_updated-2.docx+1

**Gestione bug e ruolo dell’AI**

Il bug fixing, già in questa fase, l’ho sempre gestito io con backtracing manuale:

- leggo il log (se è troppo lungo lo faccio sintetizzare dall’AI),
- risalgo la catena di chiamate dalla prima funzione che riceve la richiesta fino al punto esatto in cui nasce l’errore,
- una volta identificata la riga da cambiare, posso occasionalmente far scrivere all’AI la versione “corretta” se sono molto stanco e il fix è un’operazione ripetitiva (tipo sostituire un’eccezione generica o aggiungere un controllo in un if),
- in quel caso copioincollo consapevolmente, come si farebbe con un robot chirurgico che esegue l’azione precisa decisa dal chirurgo.devlog\_scribe\_rework\_2026\_updated-2.docx+1

L’AI qui è uno strumento di precisione: non decide il design, esegue compiti delicati e ripetitivi seguendo le mie istruzioni.

**Endpoint async e primi test**

Nel prototipo ho definito un API per ogni operazione, basata su async def per non bloccare il frontend durante import, salvataggi e operazioni con il disco.
All’inizio usavo async def anche dove non c’erano ancora await reali, per ignoranza delle implicazioni concrete dell’asincrono, ma l’obiettivo era già avere un backend non bloccante.

Arrivato intorno alla 0.3.6 avevo:

- import DOCX funzionante,
- endpoint principali implementati,
- un’architettura ancora fragile ma abbastanza completa da permettere i primi test d’integrazione e la configurazione del CI/CD con GitHub Actions e semantic versioning.scoring-scribe-5.txt+1

Per il CI/CD mi sono appoggiato all’AI come se fosse un senior:

- sapevo che avrei potuto provare a configurarlo da solo, ma il rischio era avere pipeline che sembravano funzionare e in realtà non testavano nulla,
- ho preferito far generare all’AI la configurazione di GitHub Actions e del semantic versioning, per avere una base funzionante e verificata.scoring-scribe-5.txt+1

Da quel momento ho adottato una regola: push solo dopo che l’ultima funzionalità aveva i suoi test specifici, e merge sul main solo dopo il passaggio del CI; i commit di tipo fix o chore arrivano solo dopo aver scritto test che coprono il comportamento corretto.scoring-scribe-5.txt+2

-----
**Primo refactoring 0.4 – 0.4.6: Single Responsibility e Adapter/Dispatcher**

**Motivazione del refactoring**

Quando il backend è diventato abbastanza grande (verso 0.3.6) mi sono accorto che la base era troppo traballante per pensare di integrare l’AI nel prodotto in modo serio.devlog\_scribe\_rework\_2026\_updated-2.docx+1\
C’erano troppe funzioni grosse, troppe eccezioni generiche e una qualità del codice che non mi dava fiducia sul medio periodo.scoring-scribe-5.txt+1

Ho deciso quindi di fare un primo refactoring “interno” senza stravolgere completamente l’architettura:

- ridurre la complessità delle funzioni,
- migliorare Single Responsibility,
- centralizzare la gestione delle richieste API.refactoring\_devlog-4.docx+1

**Split per Single Responsibility**

Nella fase 0.4–0.4.6 ho preso le funzioni più grandi e le ho esplose in unità più piccole, ognuna con una responsabilità chiara.
Questa operazione ha migliorato leggibilità e manutenzione, ma non toccava ancora il modo in cui il backend esponeva le API al frontend.devlog\_scribe\_rework\_2026\_updated-2.docx+1

**Endpoint singolo e adapter/dispatcher**

Il passo successivo è stato passare da tanti endpoint poco coerenti a un modello di “endpoint singolo” con:

- un pacchetto standardizzato di richiesta dal frontend,
- un handler/dispatcher centralizzato che, in base ai valori del pacchetto, decideva quale funzione chiamare.

Ho implementato:

- un mapper basato su dizionari Python per sostituire lunghe catene di if/else,
- un dispatcher che fungeva da unico punto di smistamento delle operazioni.

A 0.4.6 la situazione era questa:

- tutta la gestione delle azioni era centralizzata,
- l’espansione delle operazioni era buona (bastava aggiornare le mappe),
- ma la manutenibilità a lungo termine era ancora bassa, perché l’endpoint singolo e il dispatcher diventavano un punto di accoppiamento forte e di complessità nascosta.devlog\_scribe\_rework\_2026\_updated-2.docx+1

Col senno di poi, l’adapter/dispatcher è stata una buona idea per togliere if/else e testare il mio modo di orchestrare le azioni, ma non era una soluzione scalabile: col tempo l’astrazione si è consumata e ha iniziato a ostacolare l’evoluzione, diventando più un residuo tecnico che un vantaggio architetturale.refactoring\_devlog-4.docx+1

**Frontend: ingresso di Angular / Electron**

In parallelo, nella 0.4.x ho iniziato a lavorare seriamente sulla parte frontend con Angular e Electron:

- Angular per avere un framework strutturato, completo e opinato, simile a FastAPI dal lato frontend (piuttosto che comporre manualmente stack React + mille librerie).refactoring\_devlog-4.docx+1
- Electron per impacchettare il frontend in un’app desktop, mantenendo l’approccio localfirst.refactoring\_devlog-4.docx+1

Ho impostato uno stato reattivo basato su RxJS (Observable, BehaviorSubject) e, dove possibile, Signals, per avere una UI pushbased che reagisce ai cambiamenti invece di pilotare tutto in modo imperativo.refactoring\_devlog-4.docx+1\
In questa fase non c’era ancora autosave, ma già la direzione era chiara: in futuro salvataggio con debounce o timer, senza bloccare l’utente e senza saturare il disco.refactoring\_devlog-4.docx+1

**Blocco sull’AI feature e decisione del refactoring totale**

Arrivato a 0.4.6, con backend e frontend funzionanti e una buona batteria di integration test, mi sono fermato di nuovo davanti all’idea di integrare l’AI come feature utente.devlog\_scribe\_rework\_2026\_updated-2.docx+1\
Guardando il codice, ho visto troppo spaghetti code residuo, troppe eccezioni standard, troppo coupling in adapter/dispatcher e poca manutenibilità per aggiungere una componente complessa come l’AI in sicurezza.devlog\_scribe\_rework\_2026\_updated-2.docx+1

A quel punto ho deciso per un refactoring totale: ho preso il codice 0.4.6 come base “a destra” e ho iniziato sulla sinistra con file vuoti, riscrivendo il backend in modo sistematico.refactoring\_devlog-4.docx+1

-----
**Refactoring totale 0.4.6 → 0.5.0 / 0.5.1 / 0.5.2**

**Strategia: file vuoto a sinistra, codice vecchio a destra**

Il refactoring l’ho impostato in modo drastico:

- a sinistra file nuovo, vuoto,
- a destra file vecchio della 0.4.6 come riferimento.refactoring\_devlog-4.docx+1

Ho riprogettato:

- l’architettura REST,
- il modo di identificare le risorse,
- la gestione dei path,
- la persistenza,
- la struttura dei manager e dei router FastAPI.refactoring\_devlog-4.docx+1

Le versioni 0.5.0, 0.5.1 e 0.5.2 rappresentano l’introduzione del nuovo backend e tre cicli di fix e rifinitura, partendo dal push successivo alla 0.4.6.DevLog-3.docx+1

**Filesystem come Single Source of Truth**

Ho formalizzato l’idea che il filesystem è la Single Source of Truth (SSoT): niente database di mapping, niente SQL/NoSQL, solo file JSON che descrivono progetti, capitoli e schede.refactoring\_devlog-4.docx+1

Scelte chiave:

- nessuna tabella intermedia: la lista delle risorse viene generata ondemand da ciò che esiste su disco (es. scandendo cartelle e metadati).devlog\_scribe\_rework\_2026\_updated-2.docx+1
- se l’utente sposta o rinomina file a mano, è il sistema che si riallinea al disco, non il contrario.refactoring\_devlog-4.docx+1

Questo elimina il problema dei record fantasma e dei job di riconciliazione tra DB e disco che in un’app desktop sarebbero inevitabili.

**Path assoluto come identità e PathResolver ZeroTrust**

Per evitare mapping fragili e mantenere REST puro ho deciso che l’identità di una risorsa è il suo path assoluto sul disco, codificato in Base64 URLsafe.devlog\_scribe\_rework\_2026\_updated-2.docx+1

Ho introdotto una classe PathResolver con responsabilità precise:

- encode\_id(path: Path) -> str: converte un path assoluto in ID Base64 URLsafe, senza padding, per usarlo in URL e payload.
- decode\_id(id: str) -> Path: fa il percorso inverso, ricostruendo il path reale dal Base64.
- metodi per risolvere il root del progetto e le sottocartelle in base al tipo di modello (metadati progetto, capitoli, schede, backup, ecc.).
- logica di generazione di nomi file univoci, con prefissi numerici per ordinamento, quando più capitoli hanno lo stesso titolo.

Ho applicato una politica di sicurezza ZeroTrust sui percorsi:

- validazione dura dei path: blocco directory di sistema, root pericolose, percorsi al di fuori delle aree consentite.
- controllo delle estensioni attese per ogni tipo (.json, .moonlit, ecc.).
- corsia speciale per percorsi di test (es. pytest, AppData/Local/Temp) per permettere ai test di lavorare su disco reale senza aggirare i guardrail.

Il frontend non compone mai path: tratta gli ID Base64 come chiavi opache e li rimanda al backend, che è l’unico responsabile di sapere dove stanno fisicamente i file.devlog\_scribe\_rework\_2026\_updated-2.docx+1

**Capitolo atomico e metadati leggeri**

Nel refactoring ho codificato la scelta del “capitolo atomico”:

- un file per capitolo, con limite consigliato di circa 5k parole per file di testo,
- separazione netta tra nome file fisico e titolo logico del capitolo (il titolo è nel JSON, validato da Pydantic).

Vantaggi:

- performance UI: lavorare su 5k parole è immediato, lavorare su 300k in un unico file blocca qualsiasi editor;
- integrità: se un file si corrompe, il danno è confinato a un capitolo, non all’intero libro;
- compatibilità con AI locale: posso passare al modello solo il capitolo rilevante, senza saturare la memoria.devlog\_scribe\_rework\_2026\_updated-2.docx+1

Per la dashboard ho tenuto i metadati separati dal testo:

- file minuscoli (circa 1KB) che contengono solo statistiche e stato (parole, caratteri, stato, timestamp ultima modifica),
- caricamento lazy del contenuto completo solo quando l’utente apre effettivamente il capitolo.devlog\_scribe\_rework\_2026\_updated-2.docx+1

**Scrittura atomica, DLP e backup intelligenti**

In questa fase ho semplificato e rinforzato la strategia di scrittura atomica:

- scrittura su file temporaneo,
- rename sul file definitivo,
- gestione degli errori spostata da codice artigianale a una libreria pensata per atomic writes, dove possibile.devlog\_scribe\_rework\_2026\_updated-2.docx+1

Ho agganciato a questa logica un sistema DLP:

- dirty checking lato frontend: se il contenuto non è cambiato in modo significativo rispetto all’ultima versione salvata, il frontend non invia la richiesta di salvataggio.devlog\_scribe\_rework\_2026\_updated-2.docx+1
- guardrail tipo “foglio bianco”: se un file sopra una certa soglia di parole viene improvvisamente svuotato, il sistema blocca il salvataggio per evitare che un bug o una selezione accidentale cancellino il lavoro.

La rotazione di backup l’ho resa più intelligente:

- schema nonno/padre/figlio con tre slot per capitolo o progetto,
- rotazione solo quando il contenuto è realmente diverso,
- timer (circa 5 minuti) per evitare di riempire gli slot con copie praticamente identiche create da salvataggi ravvicinati.devlog\_scribe\_rework\_2026\_updated-2.docx+1

**Architettura REST a strati: FastAPI, ScribeManager, ProjectManager**

Nel refactoring ho abbandonato l’idea dell’endpoint singolo con adapter/dispatcher generico e sono passato a un’architettura REST più pulita e tipizzata.

Strati principali:

- API Layer: router FastAPI distinti per progetti, capitoli e schede (project, chapters, sheets), tutti async def e stateless; ogni endpoint lavora con modelli Pydantic ScribeMinimalRequest e ScribeResponse[T] per standardizzare input e output.devlog\_scribe\_rework\_2026\_updated-2.docx+1
- Service Layer: ScribeManager come nastro trasportatore tra HTTP e dominio; costruisce una ScribeRequest (model, action, project\_id Base64, payload tipizzato), sceglie l’handler giusto e ritorna sempre una ScribeResponse[T].devlog\_scribe\_rework\_2026\_updated-2.docx+1
- Domain Layer: ProjectManager come Facade, più registri (ChapterRegistry, SheetsRegistry) ed enum (ModelType, StatusType); qui vivono la logica di business e la coerenza tra dati e filesystem.devlog\_scribe\_rework\_2026\_updated-2.docx+1
- Infrastructure Layer: PathResolver, ProjectFileSystemNew, Persistence/storage, import DOCX, scrittura atomica e interazione con il disco.refactoring\_devlog-4.docx+1

Ho eliminato completamente il vecchio adapter/dispatcher centrale:

- prima centralizzava la traduzione tra endpoint e logica interna,
- col tempo i service hanno iniziato a “spacchettare” i dati e a passare solo subset di campi, segnale che l’astrazione non stava più reggendo,
- rimuoverlo e distribuire esplicitamente le responsabilità tra ScribeManager, ProjectManager e PathResolver ha reso il flusso dati più trasparente e testabile.devlog\_scribe\_rework\_2026\_updated-2.docx+1

**Async dove serve, sync dove conta**

Ho mantenuto l’uso esteso di async per:

- import DOCX,
- creazione di progetti, capitoli e schede,
- operazioni di lettura e retrieval,
- scansione dei metadati.refactoring\_devlog-4.docx+1

Ma per il salvataggio ho scelto deliberatamente un tratto finale sincrono sul disco:

- quando l’utente preme “salva”, il contratto deve essere “ho salvato davvero”, non “ho messo in coda il lavoro”;
- per questo la parte di scrittura su disco è sincrona e protetta da try/raise/return chiari, mentre il frontend blocca le azioni concorrenti durante il salvataggio.devlog\_scribe\_rework\_2026\_updated-2.docx+1

È una scelta progettuale consapevole: async come strumento, non come dogma.

**Frontend reattivo e niente WebSocket inutili**

Sul frontend, nel refactoring, ho consolidato l’approccio:

- stato esposto come BehaviorSubject/Observable e Signals,
- RxJS usato per dirty checking (distinctUntilChanged, ecc.) e per ridurre i render inutili.refactoring\_devlog-4.docx+1

Non ho introdotto WebSocket, perché:

- l’app è offline/localfirst,
- non ci sono stream continui reali (niente multiutente o notifiche push da server remoto),
- tenerli aperti avrebbe aggiunto complessità e overhead senza benefici concreti.devlog\_scribe\_rework\_2026\_updated-2.docx+1

La mancanza di autosave resta un limite consapevole, ma con una direzione già chiara: salvataggi periodici o con debounce dopo inattività, appoggiati alla stessa infrastruttura DLP e di backup già presente.refactoring\_devlog-4.docx+1

**Import DOCX rifinito e uso prudente dell’AI**

Nel refactoring ho rivisto e ottimizzato l’import DOCX:

- ho continuato a usare l’AI come “robot di precisione” per porzioni di codice complesse,
- ma ho basato il bug fixing su backtracing manuale e comprensione reale della codebase.devlog\_scribe\_rework\_2026\_updated-2.docx+1

L’AI mi è stata utile soprattutto per:

- leggere e sintetizzare log lunghi,
- confrontare pattern e best practice,
- scrivere frammenti di codice precisi quando il contesto era già definito da me.

Non le ho delegato il controllo dell’architettura; ogni modifica si è chiusa con verifica manuale e test.

-----
**Qualità del codice, test e punteggi**

Per misurare i miglioramenti ho usato Pylint e altri tool di scoring:

- sul prototipo le analisi Pylint hanno dato un punteggio attorno a 6.04/10, con molti warning e moduli deboli (eccezioni generiche, logging non ottimizzato, import non usati, ecc.).
- dopo il refactoring 0.5.x il punteggio è salito fino a circa 9.10/10, con una run intermedia intorno a 8.89/10.scoring-scribe-5.txt+1

Restano warning e punti da migliorare, fra cui:

- eccezioni troppo generiche in alcuni punti,
- logging con fstring non lazy,
- type hinting perfezionabile,
- residui di import ciclici e alcune parti ancora meno solide di altre.

Per essere la prima volta che affrontavo un backend di questo tipo e l’uso sistematico di Pylint, questi punteggi li ho ottenuti da solo, senza esperienza precedente su codebase strutturate in Python.scoring-scribe-5.txt+1

Sul fronte test ho:

- test unitari sui handler del service layer (ScribeManager): usando unittest.mock, MagicMock e AsyncMock verifico che una ScribeRequest chiami il metodo giusto di ProjectManager con i parametri corretti.refactoring\_devlog-4.docx+1
- test API con httpx.AsyncClient e ASGITransport: faccio richieste reali ai router FastAPI (/api/project, /api/chapters, /api/sheets), con override delle dipendenze (get\_manager) per controllare invocazioni e formato delle response (status, message, payload).devlog\_scribe\_rework\_2026\_updated-2.docx+1
- test di integrazione su disco usando tmp\_path: creo progetti reali, verifico che i file .moonlit e .json vengano creati e aggiornati, che i registry riflettano lo stato reale e che i path proibiti vengano correttamente bloccati, anche nei flussi di import DOCX.

La copertura non è ancora totale, e alcuni test sono più unit che realmente endtoend, ma questo è un limite che riconosco esplicitamente e che considero un passo successivo naturale, soprattutto sui flussi path/Base64/manager.devlog\_scribe\_rework\_2026\_updated-2.docx+1\
\
Questo devlog non è una lista di competenze, ma il tracciato di come ho progettato, scritto, rotto e rifattorizzato Moonlit Tales Scribe, dal prototipo 0.1 al backend 0.5.2.\
Da qui in poi ogni passo successivo – autosave, AI integrata, UI più profonda – si appoggia su questa base concreta: filesystem come contratto, API tipizzate, test automatici e misure oggettive sulla qualità del codice.

-----
**Pylint – panoramica generale**

**Score complessivo**

|**Fase**|**Pylint score**|
| :- | :- |
|Prototipo|6\.04/10|
|Postrefactoring|9\.10/10|



-----
**Prototipo – dettagli per modulo**

**Backend API e router**

|**Modulo**|**Score**|
| :- | :- |
|app/*\_init*\_.py|100\.00|
|app/api/api\_router.py|100\.00|
|app/api/*\_init*\_.py|100\.00|
|app/api/v1/*\_init*\_.py|100\.00|
|app/api/v1/endpoints/api\_projects.py|53\.38|
|app/api/v1/endpoints/api\_registry.py|100\.00|
|app/api/v1/endpoints/api\_system.py|100\.00|
|app/api/v1/endpoints/*\_init*\_.py|100\.00|



**Backend core (logica, import, filesystem)**

|**Modulo**|**Score**|
| :- | :- |
|app/core/app\_setup.py|71\.58|
|app/core/constants.py|60\.43|
|app/core/docx\_import.py|38\.61|
|app/core/project\_file\_system.py|80\.61|
|app/core/project\_manager.py|43\.74|
|app/core/registry\_manager.py|65\.06|
|app/core/*\_init*\_.py|100\.00|



**Modelli (domain models)**

|**Modulo**|**Score**|
| :- | :- |
|app/models/chapters\_registry.py|100\.00|
|app/models/chapter\_metadata.py|100\.00|
|app/models/chapter\_save\_request.py|100\.00|
|app/models/chapter\_stats.py|100\.00|
|app/models/env\_metadata.py|100\.00|
|app/models/project\_metadata.py|83\.53|
|app/models/registry.py|100\.00|
|app/models/requests.py|100\.00|
|app/models/save\_sheet\_request.py|100\.00|
|app/models/sheets\_list.py|100\.00|
|app/models/tiptap.py|100\.00|
|app/models/*\_init*\_.py|100\.00|



**Test**

|**Modulo**|**Score**|
| :- | :- |
|app/tests/test\_api.py|61\.51|
|app/tests/test\_atomic\_file\_io.py|75\.41|
|app/tests/test\_docx\_import.py|78\.02|
|app/tests/test\_project\_manager.py|90\.96|
|app/tests/test\_reg\_manager.py|70\.06|
|app/tests/test\_setup.py|91\.92|
|app/tests/*\_init*\_.py|100\.00|



**Utils e entrypoint**

|**Modulo**|**Score**|
| :- | :- |
|app/utils/docx\_preprocessing.py|91\.48|
|app/utils/file\_io.py|59\.92|
|app/utils/*\_init*\_.py|100\.00|
|main.py|88\.04|



-----
**Postrefactoring – dettagli per modulo**

**Backend API e router**

|**Modulo**|**Score**|
| :- | :- |
|app/*\_init*\_.py|100\.00|
|app/api/api\_router.py|100\.00|
|app/api/*\_init*\_.py|100\.00|
|app/api/v1/*\_init*\_.py|100\.00|
|app/api/v1/endpoints/chapters.py|100\.00|
|app/api/v1/endpoints/project.py|100\.00|
|app/api/v1/endpoints/sheets.py|100\.00|
|app/api/v1/endpoints/system.py|84\.00|
|app/api/v1/endpoints/*\_init*\_.py|100\.00|



**Backend core (logica, import, filesystem, manager)**

|**Modulo**|**Score**|
| :- | :- |
|app/core/app\_setup.py|69\.26|
|app/core/constants.py|60\.19|
|app/core/docx\_import\_new.py|48\.32|
|app/core/exceptions.py|100\.00|
|app/core/logger\_config.py|80\.84|
|app/core/project\_file\_system\_new.py|51\.57|
|app/core/project\_manager\_new.py|45\.08|
|app/core/scribe\_manager.py|100\.00|
|app/core/*\_init*\_.py|100\.00|



**Modelli (domain models)**

|**Modulo**|**Score**|
| :- | :- |
|app/models/chapters\_registry.py|100\.00|
|app/models/chapter\_metadata.py|100\.00|
|app/models/enums.py|100\.00|
|app/models/env\_metadata.py|100\.00|
|app/models/path\_resolver\_response.py|100\.00|
|app/models/project\_metadata.py|100\.00|
|app/models/registry.py|100\.00|
|app/models/request\_response.py|100\.00|
|app/models/SheetsRegistry.py|100\.00|
|app/models/tiptap.py|100\.00|
|app/models/*\_init*\_.py|100\.00|



**Test**

|**Modulo**|**Score**|
| :- | :- |
|app/tests/test\_api.py|38\.54|
|app/tests/test\_api\_injection\_from\_file.py|67\.12|
|app/tests/test\_new\_import.py|57\.15|
|app/tests/test\_new\_manager.py|58\.48|
|app/tests/test\_ollama.py|82\.84|
|app/tests/*\_init*\_.py|100\.00|



**Utils e entrypoint**

|**Modulo**|**Score**|
| :- | :- |
|app/utils/docx\_preprocessing.py|86\.23|
|app/utils/master\_reg\_helper.py|78\.50|
|app/utils/path\_resolver.py|59\.05|
|app/utils/storage.py|43\.52|
|app/utils/*\_init*\_.py|100\.00|
|main.py|85\.46|



-----
**Warning ed errori principali (postrefactoring)**

**Tipi di issue ancora presenti**

- Eccezioni troppo generiche: diversi punti in cui viene catturato Exception invece di eccezioni specifiche (W0718 broad-exception-caught) in system.py, app\_setup.py, project\_file\_system\_new.py, project\_manager\_new.py, storage.py, ecc.
- Logging non ottimizzato: uso di fstring dirette nei log (logging-fstring-interpolation), dove sarebbe preferibile il lazy formatting con %s.
- Struttura del controllo di flusso: no-else-return, no-else-raise, inconsistent-return-statements in alcune funzioni di constants.py, storage.py, project\_manager\_new.py.
- Import e simboli non usati: vari unused-import su moduli come docx\_import\_new.py, chapter\_metadata.py, env\_metadata.py, registry.py, request\_response.py.
- Nomi e stile: qualche nome non snake\_case (metadataFileName, SheetsRegistry.py) e stringhe “sospese” (pointless-string-statement).
- Architettura: alcuni cyclic-import che coinvolgono main.py, project\_file\_system\_new, storage, request\_response, path\_resolver.

I punteggi alti non significano assenza di problemi: Pylint evidenzia ancora warning su eccezioni generiche, logging, stile e qualche import ciclico; li considero una lista esplicita di punti da raffinare nelle prossime iterazioni.

-----
**Pylint – riepilogo per categoria**

**Prototipo – media per categoria**

|**Categoria**|**Moduli inclusi (esempi)**|**Score medio**|
| :- | :- | :- |
|Backend core|app/core/\*|~60–65|
|API e router|app/api/\*, app/api/v1/endpoints/\*|~85–90|
|Modelli|app/models/\*|~98–100|
|Utils|app/utils/\*|~80–85|
|Test|app/tests/\*|~78–80|
|Entrypoint|main.py|88\.04|



**Postrefactoring – media per categoria**

|**Categoria**|**Moduli inclusi (esempi)**|**Score medio**|
| :- | :- | :- |
|Backend core|app/core/\*|~70–75|
|API e router|app/api/\*, app/api/v1/endpoints/\*|~96–100|
|Modelli|app/models/\*|100|
|Utils|app/utils/\*|~75–80|
|Test|app/tests/\*|~60–65|
|Entrypoint|main.py|85\.46|



Guardando i punteggi medi per categoria, il refactoring ha alzato il livello del backend core e delle API, ha consolidato i modelli al 100%, e ha reso più evidente dove i test e alcune utility hanno ancora margine di pulizia.

