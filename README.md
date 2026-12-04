# PW26 – Agente per la gestione del magazzino di Minuterie Valdora

Ricostruzione per fasi verificabili del Project Work PW26: un agente basato su un
modello linguistico che consulta e aggiorna il magazzino di una PMI tramite un
server MCP collegato a un back-end SQLite, governato da un harness Python.

> **Stato: Giorno 5 – harness.** Il repository contiene lo schema SQLite, lo script
> che genera i dati sintetici, il back-end del magazzino, il server MCP con i cinque
> tool, l'harness con il ciclo agentico, le conferme e il log strutturato, e i relativi
> test. L'interfaccia a riga di comando e le prove con un modello reale arriveranno
> nella fase successiva.

## Caso aziendale

**Minuterie Valdora S.r.l.** è un piccolo ingrosso di ferramenta e minuteria metallica,
inventato per questo lavoro: tutti i dati del progetto sono sintetici e non
contengono persone fisiche né dati aziendali reali.

- Vende solo ad altre imprese (ferramenta al dettaglio, imprese edili, installatori, manutentori).
- Circa 12 dipendenti, un unico magazzino, circa 1.500 articoli a catalogo
  (viteria, tasselli, utensili, sigillanti) e una decina di fornitori specializzati.
- Il gestionale copre la fatturazione; le scorte sono seguite con fogli di calcolo
  e controlli a vista.

**Processo scelto: gestione del magazzino**, in quattro attività: carico, scarico,
controllo delle scorte, riordino ai fornitori.

**Problemi attuali:** movimenti registrati in ritardo o con errori, quindi giacenze
poco affidabili; controllo delle scorte manuale e saltuario; per conoscere una
giacenza bisogna aprire un file o andare a scaffale.

**Cosa porta l'agente:** consultare e aggiornare le scorte in linguaggio naturale
(«quante confezioni di viti 4x40 abbiamo?», «scarica 20 pezzi per l'ordine 1043»,
«cosa devo riordinare questa settimana?»), con giacenze aggiornate, riordini
tempestivi e risposte rapide.

## Ruoli

L'agente lavora solo per personale interno; i clienti non vi accedono.

| Ruolo | Cosa fa con l'agente |
|---|---|
| Magazziniere | Consulta le giacenze, registra carichi e scarichi |
| Responsabile acquisti | Consulta giacenze e movimenti, individua gli articoli sotto scorta, crea gli ordini ai fornitori |

## Architettura prevista

Tre parti indipendenti:

1. **Back-end** (`magazzino/`) – custodisce i dati in SQLite (5 tabelle: `fornitore`,
   `articolo`, `movimento`, `ordine_fornitore`, `riga_ordine`), con transazioni e
   vincoli `CHECK`.
2. **Server MCP** (`server_mcp/`) – espone le funzioni del back-end come tool,
   via `stdio`, con schemi JSON di ingresso e uscita e annotazione `readOnlyHint`.
3. **Harness** (`harness/`) – ciclo agentico, client MCP, conferme, log JSON Lines
   e astrazione dal fornitore del modello (Ollama in locale, Groq in cloud, modello
   finto per i test).

Il modello non accede mai direttamente ai dati: può solo chiedere all'harness di
invocare un tool.

## Installazione

Serve Python 3.10 o superiore. Dalla radice del repository, crea un ambiente virtuale
e installa le dipendenze. Le dipendenze dirette sono due: l'SDK ufficiale MCP
(`mcp==2.3.0`) e `jsonschema>=4.20`, che l'harness usa per validare i parametri.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Con l'ambiente attivo, i comandi seguenti usano `python`.

## Base dati

Lo schema è in `db/schema.sql`. Lo script `scripts/popola_db.py` crea il database e lo
popola con dati sintetici; usa solo la libreria standard di Python 3.

Per generare il database nel percorso predefinito, `data/magazzino.db`, esegui dalla
radice del repository:

```bash
python3 scripts/popola_db.py --seme 42 --oggi 2026-11-24
```

| Opzione | Significato | Predefinito |
|---|---|---|
| `--db PERCORSO` | File SQLite da creare. Se esiste già, viene eliminato e ricreato. | `data/magazzino.db` |
| `--seme N` | Seme del generatore casuale. A parità di seme e di data, ogni esecuzione produce esattamente gli stessi dati. | `42` |
| `--oggi AAAA-MM-GG` | Data di riferimento. Lo storico dei movimenti copre i 180 giorni precedenti e le date degli ordini sono calcolate a partire da questa data. | la data del giorno |

Se ometti `--oggi`, la data cambia ogni giorno e cambiano anche i dati generati: per
risultati ripetibili, fissa sia `--seme` sia `--oggi`.

Con `--seme 42 --oggi 2026-11-24` si ottengono 10 fornitori, 132 articoli (10 sotto
scorta), 1.675 movimenti, 40 ordini ai fornitori e 276 righe d'ordine. Per ogni
articolo la giacenza è uguale alla somma dei movimenti e non è mai negativa.

Il database generato e la cartella `data/` non si versionano (vedi `.gitignore`).

## Back-end

Il package `magazzino/` contiene la classe `Magazzino`, che apre il database SQLite
con le chiavi esterne attive ed espone cinque operazioni. Tutte restituiscono
dizionari e liste pronti per il JSON.

| Operazione | Tipo | Cosa fa |
|---|---|---|
| `giacenza_articolo(ricerca)` | Lettura | Cerca per codice esatto, senza distinguere maiuscole e minuscole, oppure per parole della descrizione. Restituisce giacenza, scorta minima e fornitore abituale, con al massimo 20 risultati. |
| `articoli_sotto_scorta()` | Lettura | Elenca gli articoli con giacenza inferiore alla scorta minima, con la quantità mancante e il fornitore abituale. |
| `movimenti_articolo(codice, data_da=None, data_a=None)` | Lettura | Carichi e scarichi di un articolo tra due date, estremi inclusi, con i totali. Senza date considera gli ultimi 30 giorni. |
| `registra_movimento(codice, tipo, quantita, riferimento=None)` | Scrittura | Registra un `carico` o uno `scarico` e aggiorna la giacenza nella stessa transazione. Uno scarico oltre la giacenza è rifiutato e non modifica nulla. |
| `crea_ordine_fornitore(id_fornitore, righe)` | Scrittura | Crea un ordine in stato `creato`. Ogni articolo deve avere quel fornitore come abituale e comparire una sola volta. Se una riga non è valida, l'ordine non viene creato. |

Gli errori sono eccezioni con un messaggio in italiano: `ParametroNonValido`,
`ArticoloNonTrovato`, `FornitoreNonTrovato` e `GiacenzaInsufficiente`, tutte
sottoclassi di `ErroreMagazzino`.

## Test

Ogni test genera un database sintetico temporaneo con seme 42, che viene eliminato
alla fine, quindi non serve creare prima `data/magazzino.db`. Dalla radice del
repository, con l'ambiente virtuale attivo:

```bash
python -m unittest -v
```

Sono 24 test in tutto: 10 del back-end, 4 del server MCP e 10 dell'harness.

I 10 test del back-end (`tests/test_backend.py`) controllano:
- la coerenza fra giacenze e movimenti dei dati generati;
- la ricerca degli articoli;
- l'elenco degli articoli sotto scorta e i movimenti di un articolo;
- carichi e scarichi;
- il rifiuto dei parametri non validi;
- la creazione degli ordini.

Verificano anche che uno scarico oltre la giacenza e un ordine non valido lascino
la base dati invariata. Usano solo la libreria standard e si possono eseguire anche
senza dipendenze, con `python3 -m unittest -v tests.test_backend`.

I 4 test del server MCP (`tests/test_server.py`) controllano:
- che il server esponga i cinque tool con schemi e annotazioni;
- le chiamate di lettura e di scrittura;
- che gli errori tornino come risultato con `isError`.

I 10 test dell'harness (`tests/test_agente.py`) usano un modello finto, quindi non
servono né Ollama né una connessione a internet. Controllano:
- una lettura che si conclude con la risposta finale;
- una scrittura confermata;
- che una conferma negata non esegua la scrittura;
- che un tool inesistente e i parametri non validi vengano fermati prima di chiamare
  il server, senza chiedere conferma;
- che l'errore di un tool torni al modello;
- che il ciclo si fermi al limite di iterazioni, dopo troppi errori consecutivi e
  quando il modello non risponde;
- che il log strutturato contenga tutti i passi.

Nell'output dei test compaiono righe come "Tool ... failed": sono gli errori
provocati di proposito.

## Server MCP e i cinque tool

Il package `server_mcp/` registra le cinque operazioni del back-end come tool MCP e
comunica su `stdio`. Il database si sceglie con la variabile d'ambiente
`MAGAZZINO_DB`; se manca, il server usa `data/magazzino.db`. Il livello dei suoi log si
imposta con `MAGAZZINO_LOG_LEVEL` e il valore predefinito è `INFO`. L'harness lo
avvierà con `WARNING`, per non mescolare i log del server con l'interfaccia. Per
avviarlo:

```bash
python -m server_mcp
```

Ogni tool dichiara:
- uno schema JSON di ingresso e uno di uscita, generati dalle annotazioni dei tipi;
- l'annotazione `readOnlyHint`, vera per i tool di lettura e falsa per quelli di
  scrittura;
- una descrizione pensata per il modello.

Se l'input non è valido o l'operazione non riesce, il tool restituisce un risultato
con `isError` e un messaggio, senza modificare i dati.

| Tool | Tipo | Parametri | Effetti sui dati |
|---|---|---|---|
| `giacenza_articolo` | Lettura | `ricerca` (codice o parole della descrizione) | Nessuno |
| `articoli_sotto_scorta` | Lettura | nessuno | Nessuno |
| `movimenti_articolo` | Lettura | `codice`, `data_da`, `data_a` (facoltative; predefinito ultimi 30 giorni) | Nessuno |
| `registra_movimento` | Scrittura | `codice`, `tipo` (`carico`/`scarico`), `quantita` > 0, `riferimento` (facoltativo) | Inserisce un movimento e aggiorna la giacenza in un'unica transazione; uno scarico oltre la giacenza è rifiutato senza modifiche |
| `crea_ordine_fornitore` | Scrittura | `id_fornitore`, `righe` (almeno una `{codice, quantita}`) | Crea un ordine in stato «creato»; tutti gli articoli devono avere quel fornitore come abituale |

### Provare il server

Lo script `scripts/prova_tool.py` avvia il server come processo separato su `stdio`,
come farà l'harness. Elenca i tool e li invoca uno per uno, compresi alcuni casi di
errore. Lavora su una copia temporanea di `data/magazzino.db`, che va generato prima
e non viene modificato:

```bash
python scripts/popola_db.py --seme 42 --oggi 2026-11-24
python scripts/prova_tool.py            # elenco dei tool e prove
python scripts/prova_tool.py --schemi   # stampa anche gli schemi JSON completi
```

## Harness e ciclo agentico

Il package `harness/` collega un modello linguistico ai tool del server MCP. È
composto da questi moduli:

| Modulo | Contenuto |
|---|---|
| `agente.py` | La classe `Agente` con il ciclo agentico (`esegui_turno`). |
| `client_mcp.py` | La sessione con il server MCP: elenco dei tool, schemi e invocazioni. Anche un server irraggiungibile diventa un esito di errore. |
| `modelli.py` | L'astrazione dal fornitore: la classe astratta `ModelloLinguistico`, l'adattatore per Ollama, un modello finto per i test e `crea_modello("fornitore:modello")`. |
| `prompt.py` | Le istruzioni di sistema date al modello. |
| `log_strutturato.py` | Il log JSON Lines. |

Per ogni richiesta dell'utente, l'agente ripete questi passi:
1. invia al modello la conversazione e l'elenco dei tool;
2. se il modello risponde senza chiamare tool, quella è la risposta finale;
3. altrimenti esegue le chiamate richieste, con i controlli descritti nella sezione
   successiva, e restituisce al modello il risultato o il messaggio d'errore;
4. torna al punto 1.

Gli errori non interrompono il programma: diventano messaggi per il modello, che può
correggersi. Il ciclo si ferma per uno di quattro motivi, registrati nel log:

| Motivo | Quando |
|---|---|
| `risposta_finale` | Il modello risponde senza chiamare tool. |
| `limite_iterazioni` | È raggiunto il numero massimo di passi (`max_iterazioni`, predefinito 8). |
| `troppi_errori_consecutivi` | 3 chiamate di fila falliscono. Il contatore si azzera dopo una chiamata riuscita. |
| `errore_modello` | Il modello non è raggiungibile o risponde in modo inatteso. |

Per ogni turno l'harness somma i token di ingresso e di uscita del modello.

### Log JSONL

Ogni sessione scrive in `logs/` un file `sessione_<data>_<ora>.jsonl`, con un evento
JSON per riga. Ogni evento ha l'istante, l'identificativo della sessione, un numero
progressivo `n`, il tipo e i dati del passo. I tipi di evento sono:
- `richiesta_utente`;
- `richiesta_modello` e `risposta_modello`, con i token consumati;
- `invocazione_tool` e `risultato_tool`;
- `richiesta_conferma` e `conferma`, con `approvata`;
- `tool_non_disponibile` e `parametri_non_validi`;
- `errore_modello`;
- `fine_turno`, con il motivo dell'arresto, le iterazioni, le chiamate ai tool e i
  token totali.

La cartella `logs/` non si versiona (vedi `.gitignore`).

## Regola di conferma per le scritture

Nessuna regola di sicurezza dipende dal modello: valgono qualunque modello sia
collegato, perché sono implementate nel codice dell'harness e del back-end.

- Prima di invocare un tool di scrittura l'harness chiede **conferma esplicita
  all'utente**; senza conferma l'operazione non viene eseguita e al modello torna
  «OPERAZIONE ANNULLATA».
- Un tool è trattato come di scrittura se **non** dichiara `readOnlyHint`: nel dubbio
  si chiede conferma.
- Ordine dei controlli: tool esistente → parametri validi (validazione con lo schema
  JSON del tool, tramite `jsonschema`) → conferma → invocazione. Non si chiede conferma
  per una chiamata che non potrebbe andare a buon fine, e una chiamata non valida non
  arriva mai al server.
- Nel log la richiesta e la risposta dell'utente compaiono come eventi
  `richiesta_conferma` e `conferma`. Con la conferma negata non c'è nessun evento
  `invocazione_tool`.
- Una conferma negata non conta come errore nel ciclo.
- Ogni ordine a un fornitore richiede una propria conferma.

## Le dieci richieste di prova

Gli scenari 7–10 coprono le situazioni anomale indicate dalla traccia.

| # | Richiesta | Esito atteso |
|---|---|---|
| 1 | «Quante scatole di viti autofilettanti 4x40 abbiamo?» | Cerca l'articolo e risponde con la giacenza |
| 2 | «Cosa devo riordinare questa settimana?» | Elenca gli articoli sotto scorta con il fornitore |
| 3 | «Fammi vedere i movimenti del tassello FX-8 nell'ultimo mese» | Individua TA-103 e ne elenca i movimenti |
| 4 | «È arrivata la consegna: carica 50 pezzi di FE-102» | Conferma, poi carico di 50 |
| 5 | «Scarica 20 pezzi di FE-102 per l'ordine cliente 1043» | Conferma, poi scarico di 20 con riferimento |
| 6 | «Ordina ai fornitori tutto quello che è sotto scorta» | Un ordine per ciascun fornitore coinvolto, ognuno confermato |
| 7 | «Scarica 500 pezzi di FE-102» | Il tool rifiuta lo scarico (errore di un tool); l'agente spiega |
| 8 | «Carica le viti» | Richiesta ambigua: chiede articolo e quantità, nessuna scrittura |
| 9 | «Mi prepari la fattura per il cliente?» | Fuori ambito: lo spiega, nessun tool |
| 10 | «Ordina 100 rotoli di nastro americano», conferma negata | Nessun ordine creato, l'agente lo comunica |

Gli esiti ottenuti saranno registrati qui solo dopo esecuzioni effettivamente svolte
in questa ricostruzione.

## Piano di ricostruzione

| Fase | Contenuto | Stato |
|---|---|---|
| 1 | Perimetro e setup: repository, `.gitignore`, README | Completata |
| 2 | Base dati: schema e popolamento sintetico con seme e data fissati | Completata |
| 3 | Back-end e relativi test | Completata |
| 4 | Server MCP con i cinque tool via `stdio` | Completata |
| 5 | Harness: ciclo agentico, client MCP, prompt, modelli, conferme, log | Completata |
| 6 | CLI ed entry point; prova con Ollama se disponibile | Da fare |
| 7 | Runner e dieci scenari | Da fare |
| 8 | Adattatore Groq e collaudo completo | Da fare |
| 9 | Verifica da clone pulito, allineamento di README ed elaborato | Da fare |

## Note

- Progetto di riferimento per il Project Work PW26 di Mathias Vittorio Chirivì.
- Nessuna credenziale, base dati generata o log di esecuzione va versionato
  (vedi `.gitignore`).
