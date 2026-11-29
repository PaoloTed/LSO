# Guida Completa all'Esame Orale e alla Discussione del Progetto LSO — *Labirinto (Traccia A)*

> **Corso:** Laboratorio di Sistemi Operativi (8 CFU) — Università degli Studi di Napoli Federico II  
> **Docente:** Prof. Alberto Finzi — A.A. 2025/2026  
> **Gruppo:** Paolo Tedesco (`N86004408`), Giovanni Zapparella (`N86004763`)  
> **Fonti allineate al 100%:**
> - Consegna finale: [labirinto/](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto) *(verificata identica byte-per-byte a [Progetto/labirinto/](file:///home/paolo/Scrivania/Universita/LSO/Progetto/labirinto))*
> - Relazione finale (16 pagine): [RelazioneLso_ZapparellaGiovanni_TedescoPaolo.pdf](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/RelazioneLso_ZapparellaGiovanni_TedescoPaolo.pdf)
> - Appunti teorici del corso: [Guida_Completa_LSO.md](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md) *(rev. 4 novembre 2026, 8823 righe)*

---

## Indice

1. [Come Presentare il Progetto (Pitch di Apertura in 2 Minuti)](#1-come-presentare-il-progetto-pitch-di-apertura-in-2-minuti)
2. [Mappa Pagina-per-Pagina della Relazione PDF Consegnata](#2-mappa-pagina-per-pagina-della-relazione-pdf-consegnata)
3. [Matrice Sinottica: Progetto Labirinto $\longleftrightarrow$ `Guida_Completa_LSO.md`](#3-matrice-sinottica-progetto-labirinto-longleftrightarrow-guida_completa_lsomd)
4. [Mappa Architetturale e Inventario File Consegnati](#4-mappa-architetturale-e-inventario-file-consegnati)
5. [Analisi Dettagliata Modulo per Modulo (Codice + Relazione + Teoria LSO)](#5-analisi-dettagliata-modulo-per-modulo-codice--relazione--teoria-lso)
   - [5.1 Compilazione, GCC, ELF e Makefile](#51-compilazione-gcc-elf-e-makefile)
   - [5.2 Architettura Concorrente del Server e Socket TCP](#52-architettura-concorrente-del-server-e-socket-tcp)
   - [5.3 Protocollo Applicativo e I/O TCP Robusto (`MSG_DONTWAIT`, Framing, `MessaggioLista`)](#53-protocollo-applicativo-e-io-tcp-robusto-msg_dontwait-framing-messaggiolista)
   - [5.4 Strutture Dati, Generazione del Labirinto (Binary Tree Maze), Fog of War e Regole](#54-strutture-dati-generazione-del-labirinto-binary-tree-maze-fog-of-war-e-regole)
   - [5.5 Sincronizzazione, Mutex, Deadlock e Confronto con `es_client_merge_ERR.c`](#55-sincronizzazione-mutex-deadlock-e-confronto-con-es_client_merge_errc)
   - [5.6 Autenticazione Persistente (`users.txt`) e Logging a Basso Livello (`log.c`)](#56-autenticazione-persistente-userstxt-e-logging-a-basso-livello-logc)
   - [5.7 Client: `getaddrinfo()`, Multiplexing `select()`, Segnali, `system()` e Display ANSI](#57-client-getaddrinfo-multiplexing-select-segnali-system-e-display-ansi)
   - [5.8 Containerizzazione Docker, Namespace, Cgroups e Script Bash](#58-containerizzazione-docker-namespace-cgroups-e-script-bash)
6. [Problematiche Affrontate e Risolte Durante lo Sviluppo](#6-problematiche-affrontate-e-risolte-durante-lo-sviluppo)
7. [Banca Domande del Professore e Risposte Modello](#7-banca-domande-del-professore-e-risposte-modello)
   - [Categoria A — Architettura Generale e Multithreading Server](#categoria-a--architettura-generale-e-multithreading-server)
   - [Categoria B — Sincronizzazione, Mutex, Race Condition e Deadlock](#categoria-b--sincronizzazione-mutex-race-condition-e-deadlock)
   - [Categoria C — Socket TCP, Networking e Protocollo Applicativo](#categoria-c--socket-tcp-networking-e-protocollo-applicativo)
   - [Categoria D — Client, `select()`, Segnali e `system()`](#categoria-d--client-select-segnali-e-system)
   - [Categoria E — I/O di Basso Livello, File, Logging e Autenticazione](#categoria-e--io-di-basso-livello-file-logging-e-autenticazione)
   - [Categoria F — Logica di Gioco, Algoritmi e Casi Limite](#categoria-f--logica-di-gioco-algoritmi-e-casi-limite)
   - [Categoria G — Docker, Namespace, Cgroups e Virtualizzazione](#categoria-g--docker-namespace-cgroups-e-virtualizzazione)
   - [Categoria H — Domande Critiche / "Trabocchetto" su Codice e Relazione PDF](#categoria-h--domande-critiche--trabocchetto-su-codice-e-relazione-pdf)
   - [Categoria I — Domande di Teoria Generale LSO e Corpus Cap. 25](#categoria-i--domande-di-teoria-generale-lso-e-corpus-cap-25)
8. [Guida Pratica alla Demo Live su Due Macchine](#8-guida-pratica-alla-demo-live-su-due-macchine)
9. [Cheat Sheet Pre-Esame (Numeri Chiave e Tabella System Call)](#9-cheat-sheet-pre-esame-numeri-chiave-e-tabella-system-call)

---

## 1. Come Presentare il Progetto (Pitch di Apertura in 2 Minuti)

Come indicato nel [Cap. 0.2 di Guida_Completa_LSO.md](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L109-L120), la discussione orale verifica **architettura, problematiche affrontate, scelte implementative, protocolli adottati e collegamenti teorici**. Quando il docente ti chiede di presentare il progetto, segui questa scaletta (perfettamente coerente con la struttura della Relazione PDF):

1. **Obiettivo e architettura (Relazione pag. 2, Figura 1):** *"Abbiamo sviluppato la Traccia A — un gioco multigiocatore di esplorazione di un labirinto $21 \times 41$ con architettura Client–Server in C su Linux tramite socket TCP IPv4, usando solo system call POSIX e la libreria standard C."*
2. **Modularità e build (Relazione pag. 3, Sez. 2.1):** *"Il codice è organizzato in tre moduli: `common/` per il protocollo applicativo condiviso (evitando header duplicati), `server/` diviso tra gestione rete/thread (`server.c`), logica di gioco (`game.c`) e logging (`log.c`), e `client/` diviso tra logica/rete (`client.c`) e rendering ANSI (`display.c`). Un `Makefile` unificato compila `bin/server` e `bin/client` con `-Wall -Wextra -g -pthread -Icommon` senza warning."*
3. **Protocollo applicativo (Relazione pag. 6–9, Sez. 3):** *"Su TCP usiamo un protocollo binario strutturato centrato sulla struct `Messaggio` (1104 byte) con funzioni `invia_dati()` e `ricevi_dati()` sul pattern `send_all`/`recv_all` per gestire short read/write ed `EINTR`. L'invio usa `send(..., MSG_DONTWAIT)` per non bloccarsi su client lenti. Per non porre limiti a priori agli utenti, la lista giocatori usa una struct di supporto con Flexible Array Member (`MessaggioLista`) trasmessa dinamicamente."*
4. **Concorrenza sul server (Relazione pag. 10–11, Sez. 4.1–4.2):** *"Il server adotta il modello **thread-per-client** con `pthread_create()` e `pthread_detach()` affiancato da un `timer_thread` per il timeout globale (default 180 s) e l'invio periodico della mappa globale mascherata (default 20 s). Lo stato globale `partita` — con array dinamico dei giocatori espanso via `realloc()` a raddoppio — è protetto da `partita.mutex`, mentre il logging su `server.log` usa `log_mutex` e I/O POSIX di basso livello (`open` con `O_APPEND` e `write`). Il server non legge da `stdin` e non scrive su `stdout`."*
5. **Logica del labirinto e Client (Relazione pag. 12–15, Sez. 4.3–4.6):** *"Il labirinto è generato con un **Binary Tree Maze** su celle dispari con 4 uscite randomizzate sui bordi (sempre raggiungibili) e 15 oggetti; ogni giocatore vede inizialmente solo la propria cella e scopre finestre $5 \times 5$ permanenti. Il client risolve nomi host e IP con `getaddrinfo()`, usa `select()` su `STDIN_FILENO` e `sock_fd` per ricevere aggiornamenti asincroni senza bloccarsi sulla tastiera, e gestisce `SIGINT`/`SIGTERM` per disconnettersi ordinatamente con `MSG_ESCI`."*
6. **Containerizzazione Docker (Relazione pag. 4–5, Sez. 2.4):** *"Abbiamo inoltre incluso un ambiente Docker Compose con rete bridge personalizzata `miarete`, bind-mount di `users.txt` e `server.log`, limiti cgroups (`128m` RAM, `0.5` CPU, `30` PID) e lo script `launch_clients.sh` per il testing multi-client."*

---

## 2. Mappa Pagina-per-Pagina della Relazione PDF Consegnata

> [!TIP]
> Durante l'orale il Prof. Finzi sfoglia la vostra [Relazione PDF (16 pagine)](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/RelazioneLso_ZapparellaGiovanni_TedescoPaolo.pdf) e fa domande partendo da diagrammi, tabelle e frammenti di codice che avete inserito. Usa questa mappa per sapere **esattamente** cosa c'è in ogni pagina e quali domande può scatenare.

| Pag. PDF | Sezione nella Relazione | Contenuto Principale nella Relazione | Domande Probabili del Prof su Questa Pagina |
|---|---|---|---|
| **Copertina** | Frontespizio | Nomi e matricole (`N86004408`, `N86004763`) + mappa reale generata da `genera_labirinto()` con `P`, `O`, `E` e vista locale $5 \times 5$ evidenziata. | *"Come garantite che le 4 uscite `E` sui bordi siano sempre raggiungibili da `P`?"* (Vedi **F1**) |
| **Pag. 1** | Indice | Struttura nelle 3 sezioni richieste dalla traccia (Guida d'uso, Protocollo applicativo, Dettagli implementativi). | — |
| **Pag. 2** | Sez. 1 — Introduzione e Architettura | Sintesi del sistema + **Figura 1** (Client 1..N con `select`, Server thread-per-client + timer thread, `server.log` via `write()`, `users.txt`). | *"Perché thread-per-client sul server e `select()` sul client?"* (**A1**, **D1**) |
| **Pag. 3** | Sez. 2.1–2.2 — Moduli, Compilazione e Server | Moduli `common/`, `server/`, `client/`, flag `-Wall -Wextra -g -pthread -Icommon`, **Tabella 1** parametri server (`<porta> [timeout=180] [intervallo=20]`). | *"Cosa fa `-pthread` rispetto a `-lpthread`? Che significa `.PHONY`?"* (**5.1**) |
| **Pag. 4–5** | Sez. 2.3–2.5 — Client, Docker e Comandi | Sintassi client con `getaddrinfo()`, **Figura 2** (flowchart menu iniziale → auth → menu gioco → `select()`), Docker Compose (`miarete`, bind-mount, `128m`/`0.5`/`30`), `launch_clients.sh`, **Tabella 2** comandi (`w/a/s/d`, `l`, `h`, `q`/`Ctrl+C`) e colori ANSI. | *"Perché serve una rete bridge custom `miarete`? Che succede se superate `pids_limit: 30`? Come funziona il bind-mount?"* (**G2**) |
| **Pag. 6** | Sez. 3.1 — Formato Messaggi (`protocol.h`) | Listing completo di costanti, opcode, `InfoGiocatore` e `Messaggio`. | *"Quanti byte pesa `Messaggio`? Perché c'è padding? E su due macchine con architetture diverse?"* (**5.3**, **H2**). *(Nota: a riga 24 del listing nella PDF c'è un piccolo refuso tipografico `/` sul commento di `MSG_ERRORE`, assente nel codice vero.)* |
| **Pag. 7** | Sez. 3.2 — Codici Operativi | **Tabella 3** con codici C→S (`1..5`) e S→C (`10..15`), campi usati e significato. | *"Nel testo scrivete 12 codici ma in tabella ce ne sono 11!"* (Vedi **H10**: era presente `MSG_NOTIFICA`, poi rimosso in refactoring.) |
| **Pag. 8** | Sez. 3.3 — Flussi di Comunicazione | **Sequence diagram** Client $\leftrightarrow$ `client_handler` $\leftrightarrow$ `timer_thread` (handshake, loop di gioco, broadcast periodico ogni $T$, `MSG_ESCI` / `MSG_FINE_PARTITA`). | *"Come garantite che `MSG_MAPPA_GLOBALE` del timer non arrivi prima di `MSG_OK`?"* (**B3**, **5.5**) |
| **Pag. 9** | Sez. 3.4 — Stream TCP e `MSG_LISTA` | Spiegazione byte-stream, short read/write, `EINTR`, listing di `invia_dati()` con `MSG_DONTWAIT` (dichiarando onestamente il caso di invio parziale a buffer pieno!) e gestione dinamica `MessaggioLista`. | *"Qui a pag. 9 dite che se il buffer è pieno `invia_dati()` torna errore anche dopo invio parziale: cosa succede allo stream di quel client?"* (**H1**) |
| **Pag. 10–11** | Sez. 4.1–4.2 — Server, `realloc`, `partita.mutex` | `pthread_detach()`, `SO_REUSEADDR`/`TIME_WAIT`, `listen(..., 16)`, listing di `Labirinto`/`Giocatore`/`StatoGioco`, `realloc` (da 8 a raddoppio), flag `partecipante` vs `attivo`, invii sotto `partita.mutex` + `MSG_DONTWAIT`, gerarchia `partita.mutex` $\rightarrow$ `log_mutex`. | *"Perché non riusate gli slot `!attivo`? Perché `invia_messaggio` dentro il mutex? Può esserci deadlock con `log_mutex`?"* (**B2**, **B3**, **F2**) |
| **Pag. 12** | Sez. 4.3 — Labirinto e Fog of War | Binary Tree Maze su celle dispari, 4 uscite su coordinate dispari, 15 oggetti, spawn senza oggetti, solo propria cella visibile all'inizio, `scopri_dintorni()` con `RAGGIO_VISIBILITA = 2`. | *"Come funziona esattamente il Binary Tree Maze? Che succede se due giocatori entrano insieme su un oggetto?"* (**F1**, **F3**) |
| **Pag. 13** | Sez. 4.4 — Terminazione e `trova_vincitore()` | Timeout, `tutti_usciti()` (anche alla disconnessione dell'ultimo giocatore), idempotenza di `termina_partita()` (ritorna 1 solo al primo thread), i 3 casi del vincitore + parità (primo slot). | *"Cosa succede se il timer scade mentre l'ultimo giocatore esce? E se l'ultimo giocatore si disconnette senza essere uscito?"* (**B5**, **H7**) |
| **Pag. 14** | Sez. 4.5 — Autenticazione e Logging | `autentica_utente()` (`-5`, `-4`, `-6`, `-2`), listing completo di `log.c` (`open` con `O_WRONLY\|O_CREAT\|O_APPEND`, `0644`, `log_mutex`, `localtime`, `snprintf`, `write`), esempio di output `server.log`. | *"Perché `open`/`write` invece di `fopen`/`fprintf`? Perché `localtime()` sta nel mutex? E se `snprintf` supera 512?"* (**E1**, **H4**) |
| **Pag. 15** | Sez. 4.6 — Client (`getaddrinfo`, `select`, segnali) | `getaddrinfo()` con lista `addrinfo` e `freeaddrinfo()`, `select()` su `STDIN_FILENO` e `sock_fd`, flush dopo `scanf`, gestione `Ctrl+D`/EOF, `SIGPIPE` (`SIG_IGN`), listing di `static int loop = 1;` e `sigint_handler`. | *"Perché `static int loop` e non `volatile sig_atomic_t`? Perché `signal()` e non `sigaction()`? Cosa fa `select()` su `EINTR`?"* (**D1**, **D2**, **H3**) |

---

## 3. Matrice Sinottica: Progetto Labirinto $\longleftrightarrow$ `Guida_Completa_LSO.md`

| Argomento Tecnico | File nella Consegna Finale | Rif. Relazione PDF | Sezione in `Guida_Completa_LSO.md` | Concetti & Parole Chiave da Sapere |
|---|---|---|---|---|
| **Compilazione, GCC, Layout Memoria, ELF** | [Makefile](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/Makefile) | Pag. 3 (§2.1) | [Cap. 9 — Compilazione C e GCC (`#L1346-L1468`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L1346-L1468) | Fasi GCC, `-Wall -Wextra -g -pthread -Icommon`, Stack vs Heap (`malloc`/`realloc`), BSS, ELF, `main(argc, argv)`. |
| **Permessi ottali e `umask`** | [server/log.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/log.c#L12-L17) | Pag. 14 (§4.5.2) | [§2.8 Permessi e `umask` (`#L275-L312`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L275-L312) | Ottale `0644` (`rw-r--r--`), calcolo `mode & ~umask`, parametro `mode` usato solo con `O_CREAT`. |
| **I/O di Basso Livello POSIX (`open`/`write`/`read`)** | [server/log.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/log.c), [protocol.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/common/protocol.c) | Pag. 9, 14 | [Cap. 10 — I/O di Basso Livello (`#L1469-L1890`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L1469-L1890) | `open` (`O_WRONLY\|O_CREAT\|O_APPEND`), `write` unbuffered vs `fprintf` buffered, `errno`/`perror` (§10.4), 3 tabelle kernel (§10.5), scritture parziali con `EINTR` (§10.8). |
| **Processi, Zombie, `waitpid`, `system()`** | [client.c:84](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/client.c#L84), [display.c:59](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/display.c#L59) | Pag. 5, 15 | [Cap. 11 (`#L1891-L2537`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L1891-L2537) e [§11.9 `system()` (`#L2257-L2352`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2257-L2352) | `fork` vs thread, zombie/orfani (§11.5), `system("clear")` = `fork` + `execl("/bin/sh", "sh", "-c", ...)` + `waitpid`. |
| **Segnali POSIX (`signal`, `sigaction`, Thread)** | [server.c:188](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c#L188), [client.c:17-22,225](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/client.c#L17-L22) | Pag. 15 (§4.6.3) | [Cap. 12 (`#L2538-L2880`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2538-L2880) e [§12.8 `sigaction` (`#L2757-L2856`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2757-L2856) | `SIG_IGN`, `SIGINT`/`SIGTERM`, i **4 problemi critici di `signal()`** risolti da `sigaction()`, async-signal-safety, segnali nei thread (§12.9). |
| **IPC: Pipe, FIFO, `mmap` (Confronto)** | Scelta architetturale vs `fork()` | Pag. 2, 10 | [Cap. 13 — IPC (`#L2881-L3238`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2881-L3238) | Perché thread + socket battono `fork()` + pipe/FIFO/`mmap` (`MAP_SHARED`) per lo stato condiviso dinamico. |
| **Multithreading POSIX, LWP, `pthread_detach`, TSD** | [server/server.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c#L49-L161) | Pag. 10 (§4.1) | [Cap. 14 (`#L3239-L3645`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3239-L3645) e [§14.7 SIGPIPE/TSD (`#L3622`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3622-L3645) | Modello 1:1 / LWP (`clone`, `CLONE_VM`, `CLONE_FILES`, §14.5), `pthread_detach` (§14.4 `#L3302`), rettifica SIGPIPE/TSD (§14.7). |
| **Sincronizzazione, Mutex, CondVar, Semafori** | [server/game.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c#L110), [server/log.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/log.c#L10) | Pag. 11, 14 | [Cap. 15 (`#L3646-L4007`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3646-L4007) e [Cap. 16 (`#L4008-L4343`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4008-L4343) | 3 requisiti sez. critica (§15.1), init statica vs dinamica (§15.2), `NORMAL`/`ERRORCHECK`/`RECURSIVE` e ownership (`#L3695`), CondVar + `while` (§15.3), semafori (§15.4). |
| **Socket TCP, Endianness, `setsockopt`, Concorrenza** | [server.c:21-46](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c#L21-L46), [client.c:58-76](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/client.c#L58-L76) | Pag. 10 (§4.1.2) | [Cap. 17 — Socket (`#L4344-L5103`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4344-L5103) | `socket`/`bind`/`listen(16)`/`accept`/`connect` (§17.2), `inet_pton` vs `htonl`/`ntohl` (§17.3 `#L4459`), server thread-per-client (§17.11 `#L4930`), `SO_REUSEADDR` e altre `setsockopt` (§17.12). |
| **`send()`/`MSG_DONTWAIT`, Framing, NBO Binario** | [protocol.h](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/common/protocol.h), [protocol.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/common/protocol.c) | Pag. 6–9 (§3) | [§17.7 (`#L4720`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4720-L4735), [§17.8 (`#L4736`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4736-L4783), [§17.13 (`#L5002`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5002-L5010), [§17.14 (`#L5012`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5012-L5045) | Flag `MSG_DONTWAIT` e `MSG_NOSIGNAL`, short read/write, EOF (`read()==0`), `EAGAIN`/`EWOULDBLOCK`, serializzazione multibyte con `htonl`/`ntohl`. |
| **I/O Multiplexing con `select()`** | [client/client.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/client.c#L218-L373) | Pag. 15 (§4.6.2) | [Cap. 18 — `select()` (`#L5104-L5272`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5104-L5272) | Macro `FD_ZERO`/`FD_SET`/`FD_CLR`/`FD_ISSET` (§18.3), quando un fd è pronto (§18.4, incluso EOF!), Pattern **Master Set vs Working Set** (§18.6 `#L5180`). |
| **Segnali nelle Socket: `SIGPIPE` ed `EINTR`** | [server.c:188,227](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c#L188), [client.c:40,235](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/client.c#L40) | Pag. 9, 15 | [Cap. 19 — SIGPIPE ed EINTR (`#L5273-L5345`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5273-L5345) | Metodo A (`SA_RESTART` — nota: `select()` su Linux può comunque dare `EINTR` `#L5289`) vs Metodo B (retry manuale), `SIG_IGN` vs `MSG_NOSIGNAL`, `EPIPE`. |
| **Diagnostica Rete & DNS (`getaddrinfo`)** | [client.c:42-76](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/client.c#L42-L76) | Pag. 4, 15 (§4.6.1) | [Cap. 21 — Rete e `getaddrinfo()` (`#L5443-L5545`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5443-L5545) | `ss -tln`, `netstat -tanp`, `ip a`, `nc`, `struct addrinfo`, loop `ai_next`, `gai_strerror()`, `freeaddrinfo()`. |
| **Virtualizzazione, Container, Namespace, Cgroups, Docker** | [docker/](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/docker) | Pag. 4–5 (§2.4) | [Cap. 22](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5546-L5668), [Cap. 23](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5669-L6135), [Cap. 24 — Docker (`#L6136-L6537`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L6136-L6537) | VM vs Container (§22.7), Namespace PID/UTS/NET/MNT/IPC/USER (§23.2), Cgroups v2 (§23.4), OverlayFS (§23.5), Docker Engine (§24.1), bridge `miarete` con DNS (§24.3), `COPY` vs `ADD` (§24.4), Compose `depends_on` (§24.5), `mem_limit`/`cpus`/`pids_limit` e `test-limiti` (§24.6), Bind Mount vs Named Volume (§24.7). |
| **Esercizi d'Esame `_ERR` / `_TODO` collegati** | Pattern applicati in server, client e Docker | Pag. 11, 15 | [Cap. 25 — Corpus d'Esame (`#L6538-L8419`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L6538-L8419) | `es_client_merge_ERR.c` (§25.1.3 `#L6719`), `es_cond_wait_if_ERR.c` (§25.1.1), `es2_2_ERR.c` (§25.1.2), `es_pipe_select_TODO.c` (§25.2.2 `#L6856`), `whois_TODO.c` (§25.2.4 `#L7049`), Compito A/B Es. 5 Docker (`#L8062`, `#L8373`). |
| **Script Bash (`launch_clients.sh`)** | [docker/launch_clients.sh](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/docker/launch_clients.sh) | Pag. 5 (§2.4) | [Cap. 3 (`#L351`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L351-L477), [Cap. 6 (`#L678-L876`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L678-L876) | Shebang `#!/usr/bin/env bash`, `set -e`, parametri posizionali `$1`/`$2`, `||` corto-circuito, ciclo `for ((...))`, esecuzione in background `&`. |

---

## 4. Mappa Architetturale e Inventario File Consegnati

```mermaid
flowchart LR
    subgraph ClientSide["Client (processo single-thread)"]
        CLI["client.c\ngetaddrinfo() + select(stdin, sock_fd)\nSIGINT/SIGTERM handler"]
        DSP["display.c\nColori ANSI + vista 5x5 / 21x41"]
        CLI <--> DSP
    end

    subgraph Proto["Modulo Condiviso (common/)"]
        PR["protocol.h / protocol.c\nMessaggio (1104 B) + InfoGiocatore (40 B)\ninvia_dati(MSG_DONTWAIT) / ricevi_dati()"]
    end

    subgraph ServerSide["Server Concorrente (server/)"]
        MAIN["Main Thread (server.c)\naccept() loop"]
        CH1["client_handler #1\n(detached)"]
        CH2["client_handler #N\n(detached)"]
        TMR["timer_thread (detached)\nsleep(1): timeout + broadcast ogni T s"]
        GAME["game.c\nStatoGioco partita + partita.mutex\nLabirinto 21x41 + Giocatore* (realloc)"]
        LOG["log.c\nlog_mutex + open(O_APPEND) + write()"]

        MAIN -->|pthread_create + detach| CH1
        MAIN -->|pthread_create + detach| CH2
        MAIN -->|avvio iniziale| TMR
        CH1 --> GAME
        CH2 --> GAME
        TMR --> GAME
        GAME --> LOG
        MAIN --> LOG
        TMR --> LOG
    end

    FS1[("users.txt\ncredenziali")]
    FS2[("server.log\nlog eventi")]

    CLI <==>|TCP Stream| PR
    PR <==>|TCP Stream| CH1
    PR <==>|TCP Stream| TMR
    GAME <--> FS1
    LOG --> FS2
```

### Inventario Completo dei File nella Consegna Finale

| File | Righe | Responsabilità Principali |
|---|---:|---|
| [Makefile](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/Makefile) | 22 | Compilazione `bin/server` e `bin/client` con `gcc -Wall -Wextra -g -pthread -Icommon`, pulizia `clean`. |
| [common/protocol.h](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/common/protocol.h) | 70 | Costanti dimensioni/simboli, 11 opcode, struct `InfoGiocatore` (40 B) e `Messaggio` (1104 B), prototipi I/O. |
| [common/protocol.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/common/protocol.c) | 50 | `invia_dati()` (`send` + `MSG_DONTWAIT`), `ricevi_dati()` (`read` + EOF), `invia_messaggio()`, `ricevi_messaggio()`. |
| [server/server.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c) | 253 | `create_server_socket()`, `client_handler()`, `timer_thread()`, `main()` con parsing argomenti e ciclo `accept()`. |
| [server/game.h](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.h) | 62 | Definizioni di `Labirinto`, `Giocatore`, `StatoGioco`, `extern StatoGioco partita`, API di gioco. |
| [server/game.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c) | 568 | Generazione labirinto, autenticazione/registrazione su `users.txt`, spawn, movimento, Fog of War, lista dinamica (`MessaggioLista`), fine partita e `trova_vincitore()`. |
| [server/log.h](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/log.h) / [server/log.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/log.c) | 9 / 35 | `log_open()` con `open(..., O_WRONLY\|O_CREAT\|O_APPEND, 0644)`, `log_event()` protetto da `log_mutex`. |
| [client/client.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/client.c) | 382 | Risoluzione host/IP con `getaddrinfo()`, menu login/registrazione/gioco, `select()`, gestione `SIGINT`/`SIGTERM`/`SIGPIPE`. |
| [client/display.h](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/display.h) / [client/display.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/display.c) | 16 / 95 | Rendering colorato ANSI di mappa locale, mappa globale (con vista locale in blu), avvisi, lista giocatori, schermata uscita. |
| [docker/docker-compose.yml](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/docker/docker-compose.yml) | 28 | Rete `miarete`, bind-mount `users.txt` e `server.log`, limiti risorse (`128m`, `0.5` CPU, `30` PID). |
| [docker/Dockerfile.server](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/docker/Dockerfile.server) / [Dockerfile.client](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/docker/Dockerfile.client) | 14 / 13 | Immagini `ubuntu:22.04` con `gcc`/`make`, `COPY`, build selettiva `make bin/server` o `make bin/client`. |
| [docker/launch_clients.sh](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/docker/launch_clients.sh) | 23 | Script Bash per build condizionale, avvio server e apertura automatica di $N$ terminali client. |
| [README.md](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/README.md) / [users.txt](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/users.txt) | 82 / 5 | Istruzioni rapide e archivio credenziali iniziale (`admin`, `mario`, `paolo`, `luigi`, `giovanni`). |
| [RelazioneLso_ZapparellaGiovanni_TedescoPaolo.pdf](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/RelazioneLso_ZapparellaGiovanni_TedescoPaolo.pdf) | 16 pag. | Relazione completa in LaTeX/TikZ (Copertina + Indice + 4 sezioni con diagrammi e listati). |

---

## 5. Analisi Dettagliata Modulo per Modulo (Codice + Relazione + Teoria LSO)

### 5.1 Compilazione, GCC, ELF e Makefile

> **Riferimenti:** Relazione PDF pag. 3 (§2.1) | [Guida_Completa_LSO.md Cap. 9 (`#L1346-L1468`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L1346-L1468)

Nel [Makefile](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/Makefile):
- **Fasi GCC (§9.1–9.2):** Preprocessore (`-E`) → Compilazione in Assembly (`-S`) → Assemblaggio in file oggetto `.o` (`-c`) → Linking in eseguibile **ELF** (§9.6).
- **`CFLAGS = -Wall -Wextra -g -pthread -Icommon`:**
  - `-Wall -Wextra`: attiva i warning estesi del compilatore (compilazione pulita a **0 warning**).
  - `-g`: include i simboli di debug per `gdb` (§9.3) e strumenti di analisi (ASan/UBSan/TSan/Valgrind).
  - `-pthread`: definisce `_REENTRANT` a compile-time (rendendo thread-local `errno` e abilitando funzioni rientranti) e linka `libpthread` a link-time (preferibile rispetto al solo `-lpthread`).
  - `-Icommon`: aggiunge `common/` al path degli header, evitando `#include "../common/protocol.h"`.
- **Order-only prerequisite `| bin` (righe 10, 13):** crea `bin/` se assente, senza forzare la ricompilazione quando cambia il timestamp della directory.
- **`.PHONY: all clean` (riga 22):** evita conflitti se nella directory esistessero file chiamati `all` o `clean`.
- **Layout di memoria (§9.5):** la variabile globale `StatoGioco partita` risiede nel segmento **BSS** (dati globali non inizializzati, azzerati all'avvio); l'array `partita.giocatori`, `pfd` in `server.c`, `ml` in `invia_lista_giocatori()` e `lista` in `client.c` risiedono nello **Heap** (`malloc`/`realloc`/`free`); ogni thread ha il proprio **Stack** privato per le variabili locali (`Messaggio msg`, `log_buf`, ecc.).

### 5.2 Architettura Concorrente del Server e Socket TCP

> **Riferimenti:** Relazione PDF pag. 2, 3, 10 (§1, §2.2, §4.1) | [Guida_Completa_LSO.md §14.4–14.5 (`#L3270-L3404`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3270-L3404), [§17.2–17.5 (`#L4359-L4703`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4359-L4703), [§17.11 (`#L4913-L4941`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4913-L4941), [§17.12 (`#L4942-L5000`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4942-L5000).

In [server/server.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c):

1. **Creazione socket di ascolto (`create_server_socket`, [righe 21–46](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c#L21-L46)):**
   - `socket(AF_INET, SOCK_STREAM, 0)`: endpoint IPv4 TCP affidabile.
   - `setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt))`: come visto in [§17.12 (`#L4952`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4952-L4958) e Relazione pag. 10 (§4.1.2), consente il riavvio immediato del server sulla stessa porta anche se la vecchia connessione TCP è in **`TIME_WAIT`** (~1–4 minuti), evitando `EADDRINUSE`.
   - `htons(port)` e `htonl(INADDR_ANY)`: conversione in Network Byte Order (Big-Endian) (§17.3). `INADDR_ANY` (`0.0.0.0`) accetta connessioni da tutte le interfacce locali.
   - `bind()` con cast polimorfico `(struct sockaddr *)&server_addr` e `listen(server_fd, 16)` (backlog = 16 connessioni in attesa di `accept()`).
2. **Modello Thread-per-Client (identico al pattern [§17.11 `#L4930-L4940`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4930-L4940)):**
   - Su Linux i thread POSIX seguono il modello **1:1 (LWP — Lightweight Processes)** tramite `clone()` con memoria (`CLONE_VM`), file descriptor (`CLONE_FILES`) e disposizioni segnali (`CLONE_SIGHAND`) condivisi (§14.5).
   - Nel ciclo `accept()`, `client_fd` è copiato in `int *pfd = malloc(sizeof(int))` (con controllo `if (!pfd)`) per evitare una race condition sullo stack del `main`, e liberato con `free(arg)` all'ingresso di `client_handler()`.
   - Subito dopo `pthread_create()`, chiamiamo `pthread_detach(tid)` (Relazione pag. 10 §4.1.1; [Guida LSO §14.4 `#L3302`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3302-L3345)) così le risorse del thread sono rilasciate in automatico alla terminazione senza bloccare `accept()` su `pthread_join()`.
3. **Ciclo `client_handler` ([righe 49–121](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c#L49-L121)) e `timer_thread` ([righe 124–161](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c#L124-L161)):**
   - `client_handler` riceve `MSG_ACCESSO` o `MSG_REGISTRAZIONE`, forza `'\0'` su nickname/password, rifiuta stringhe vuote, chiama `aggiungi_giocatore()` (mappando `-1..-6` in `MSG_ERRORE`), invia la mappa globale iniziale e poi serve `MSG_MOVIMENTO`, `MSG_RICHIEDI_LISTA`, `MSG_ESCI` finché il client resta connesso; all'uscita chiama `rimuovi_giocatore()`.
   - `timer_thread` esegue `sleep(1)`, verifica sotto `partita.mutex` se `partita_finita` o `secondi >= partita.timeout` (invocando `termina_partita()` idempotente) e ogni `partita.intervallo` secondi chiama `broadcast_mappe_globali()`.
   - Rispetto rigoroso della traccia: zero `stdin`, zero `stdout`, `stderr` solo in caso di errore fatale all'avvio.

### 5.3 Protocollo Applicativo e I/O TCP Robusto (`MSG_DONTWAIT`, Framing, `MessaggioLista`)

> **Riferimenti:** Relazione PDF pag. 6–9 (§3.1–3.4) | [Guida_Completa_LSO.md §17.7 (`#L4720`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4720-L4735), [§17.8 (`#L4736`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4736-L4783), [§17.13 (`#L5002`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5002-L5010), [§17.14 (`#L5012`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5012-L5045), [Cap. 19 (`#L5273-L5345`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5273-L5345).

#### Struttura e Codici Operativi ([common/protocol.h](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/common/protocol.h))

- **11 codici operativi (Relazione pag. 7, Tabella 3):**
  - **Client → Server (5):** `MSG_ACCESSO (1)`, `MSG_MOVIMENTO (2)`, `MSG_RICHIEDI_LISTA (3)`, `MSG_ESCI (4)`, `MSG_REGISTRAZIONE (5)`.
  - **Server → Client (6):** `MSG_OK (10)`, `MSG_ERRORE (11)`, `MSG_MAPPA_LOCALE (12)`, `MSG_MAPPA_GLOBALE (13)`, `MSG_LISTA (14)`, `MSG_FINE_PARTITA (15)`.
- **Dimensioni esatte (ABI Linux x86_64):**
  - `sizeof(Messaggio) = 1104 byte` (`int tipo` 4 + `nickname` 32 + `password` 32 + `direzione` 1 + `testo` 128 + *3 B padding* + `riga/colonna/punteggio` 12 + `mappa_locale[5][5]` 25 + `mappa_globale[21][41]` 861 + *2 B padding* + `num_giocatori` 4).
  - `sizeof(InfoGiocatore) = 40 byte` (`char nickname[32]` + 2 `int`).
  - `MessaggioLista` ([game.c:485–488](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c#L485-L488)): **Flexible Array Member** C99 `InfoGiocatore lista[];`, allocata dinamicamente per `1104 + totale * 40` byte.

#### Framing TCP e `send(..., MSG_DONTWAIT)` ([common/protocol.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/common/protocol.c))

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server (client_handler)
    participant T as Server (timer_thread)

    C->>S: TCP connect() + MSG_ACCESSO / MSG_REGISTRAZIONE (1104 B)
    alt Errore auth / partita finita / nick già connesso
        S-->>C: MSG_ERRORE (testo) + close()
    else Autenticazione riuscita (dentro partita.mutex)
        S-->>C: MSG_OK (sotto mutex prima che il timer veda lo slot)
        S-->>C: MSG_MAPPA_GLOBALE iniziale (solo 1 cella scoperta)
    end
    loop Fase di gioco (Client con select su stdin + sock_fd)
        C->>S: MSG_MOVIMENTO ('w'/'a'/'s'/'d')
        S-->>C: MSG_MAPPA_LOCALE (vista 5x5, pos, punteggio, avviso)
        C->>S: MSG_RICHIEDI_LISTA
        S-->>C: MSG_LISTA (1104 B) + N * InfoGiocatore (N * 40 B)
        T-->>C: MSG_MAPPA_GLOBALE (ogni intervallo secondi, asincrona)
    end
    alt Uscita utente (q / Ctrl+C / Ctrl+D)
        C->>S: MSG_ESCI
    else Timeout oppure tutti i connessi usciti
        S-->>C: MSG_FINE_PARTITA (vincitore, punteggio)
    end
```

- **Pattern `send_all` / `recv_all` (§17.14):** poiché TCP è *byte-stream* (diversamente da UDP che è *record-oriented*, §17.10), `ricevi_dati()` e `invia_dati()` iterano finché `rimanenti > 0` gestendo *short read*, *short write*, `EINTR` (Metodo B, §19.1) e rilevando EOF (`read() == 0`, §19.2).
- **Flag `MSG_DONTWAIT` (§17.7 `#L4729`, Relazione pag. 9):** rende non bloccante **la singola `send()`** senza impostare `O_NONBLOCK` sull'intero descrittore tramite `fcntl()` (§17.13), che altrimenti avrebbe reso non bloccante anche `read()` in `client_handler`. Come esplicitato a **pag. 9 della Relazione**, se il buffer TCP è pieno, `invia_dati()` restituisce `-1` anche se ha già inviato una parte del messaggio.

### 5.4 Strutture Dati, Generazione del Labirinto (Binary Tree Maze), Fog of War e Regole

> **Riferimenti:** Relazione PDF pag. 10–13 (§4.2–4.4)

In [server/game.h](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.h) e [server/game.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c):

1. **Separazione `celle` / `oggetti` in `Labirinto`:** `celle[21][41]` contiene la topologia immutabile (`#`, `.`, `E`); `oggetti[21][41]` è la matrice booleana (`0`/`1`) dei 15 oggetti raccoglibili.
2. **Binary Tree Maze (`genera_labirinto`, [righe 15–54](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c#L15-L54), Relazione pag. 12):**
   - Inizializza tutto a `#` e `oggetti` a `0`.
   - Scandisce tutte le celle dispari `(r, c)` con $r \in [1, 19]$ e $c \in [1, 39]$, le apre come `.`, e scava verso nord (`r-1`) o verso ovest (`c-1`) a caso (tranne `(1,1)`), generando uno **spanning tree perfetto** dove tutte le celle libere sono reciprocamente collegate.
   - Colloca **4 uscite** (`E`), una per bordo, in coordinate **dispari** casuali, così ogni uscita è adiacente a un corridoio aperto ed è sempre raggiungibile.
   - Colloca **15 oggetti** (`O`) in celle interne libere e distinte.
3. **Spawn e Fog of War:** spawn casuale su cella libera priva di oggetti (`!oggetti[r][c]`); inizialmente `p->scoperte[riga][colonna] = 1` (**solo la propria cella visibile**). Ad ogni movimento riuscito, `scopri_dintorni()` rivela permanentemente il quadrato $5 \times 5$ (`RAGGIO_VISIBILITA = 2`).
4. **Array Dinamico (`realloc`) e `attivo` vs `partecipante` (Relazione pag. 11 §4.2.1):**
   - Capacità iniziale `8`, poi raddoppio (`* 2`, costo ammortizzato $O(1)$), salvando in `nuovi_giocatori` prima di sovrascrivere `partita.giocatori` e azzerando i nuovi slot con `memset`.
   - `aggiungi_giocatore()` cerca slot con `!partecipante` (non `!attivo`), così `punteggio` e `uscito` dei giocatori disconnessi rimangono intatti per `trova_vincitore()`.
5. **Condizioni di Fine Partita e `trova_vincitore()` (Relazione pag. 13 §4.4):**
   - Fine per timeout (`timer_thread`) oppure `tutti_usciti()` dopo un'uscita (`muovi_giocatore`) o una disconnessione (`rimuovi_giocatore`) — inclusa la disconnessione dell'ultimo giocatore.
   - `termina_partita()` è idempotente sotto mutex (`1` solo al primo thread che chiude).
   - Regole `trova_vincitore()`: 1 uscito → vince lui; $>1$ usciti → max `punteggio` **solo tra gli usciti**; 0 usciti → max `punteggio` tra tutti i `partecipante` (anche disconnessi); parità → primo slot; nessun partecipante → `-1`.

### 5.5 Sincronizzazione, Mutex, Deadlock e Confronto con `es_client_merge_ERR.c`

> **Riferimenti:** Relazione PDF pag. 11 (§4.2.2) | [Guida_Completa_LSO.md §15.1–15.2 (`#L3649-L3727`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3649-L3727), [§25.1.2 `es2_2_ERR.c` (`#L6654`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L6654-L6717), [§25.1.3 `es_client_merge_ERR.c` (`#L6719-L6784`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L6719-L6784).

1. **Due mutex con inizializzazione distinta (§15.2):** `partita.mutex` (dinamica `pthread_mutex_init` in `inizializza_gioco()`) e `log_mutex` (statica `PTHREAD_MUTEX_INITIALIZER` in `log.c`).
2. **Confronto diretto con `es_client_merge_ERR.c` (§25.1.3):**
   - Nell'esercizio d'esame `es_client_merge_ERR.c`, `receiver` tiene il mutex su una **`recvfrom()` bloccante**, causando deadlock col `sender`.
   - Nel nostro server la **`read()` (`ricevi_messaggio`) è sempre fuori mutex** ([server.c:109](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c#L109)). Gli **invii** avvengono sotto `partita.mutex` **solo perché usano `send(..., MSG_DONTWAIT)`** (non bloccante), ottenendo i due benefici descritti a **pag. 11 della Relazione**: (1) invii serializzati sullo stesso socket (niente interleaving tra `client_handler` e `timer_thread`, `MSG_OK` sempre prima delle mappe, protezione di `close(fd)` in `rimuovi_giocatore()`), (2) nessun blocco del mutex in attesa del buffer TCP.
3. **Ordinamento gerarchico dei lock (Relazione pag. 11):** `partita.mutex` $\prec$ `log_mutex` (mai inverso) → assenza di attesa circolare → **nessun deadlock**.
4. **Indici interi invece di puntatori:** `client_handler` usa `int indice_giocatore`, immune a spostamenti di `partita.giocatori` causati da `realloc()`.

### 5.6 Autenticazione Persistente (`users.txt`) e Logging a Basso Livello (`log.c`)

> **Riferimenti:** Relazione PDF pag. 14 (§4.5) | [Guida_Completa_LSO.md §2.8 (`#L275-L312`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L275-L312), [§10.1–10.5 (`#L1472-L1691`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L1472-L1691).

- **Autenticazione (`autentica_utente` in `server/game.c`):** eseguita sotto `partita.mutex` (serializza lettura/scrittura su `users.txt`), usa `fscanf(f, "%31s %31s", ...)` contro stack buffer overflow, distingue `MSG_ACCESSO` (`-5` utente non registrato, `-4` password errata) da `MSG_REGISTRAZIONE` (`-6` nickname già registrato, altrimenti append `"a"` + `fflush` + `fclose`), seguita dal check `-2` (*"Nickname già connesso"*) in `aggiungi_giocatore()`.
- **Logging (`server/log.c`, Relazione pag. 14):** `open(path, O_WRONLY | O_CREAT | O_APPEND, 0644)` + `write()` sotto `log_mutex`. I/O unbuffered crash-safe, `O_APPEND` atomico nel kernel, `0644 & ~umask`, e `log_mutex` protegge anche `localtime()` (non thread-safe; alternativa rientrante `localtime_r`).

### 5.7 Client: `getaddrinfo()`, Multiplexing `select()`, Segnali, `system()` e Display ANSI

> **Riferimenti:** Relazione PDF pag. 4–5, 15 (§2.3, §2.5, §4.6) | [Guida_Completa_LSO.md §11.9 (`#L2257`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2257-L2352), [§12.8 (`#L2757`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2757-L2856), [§14.7 (`#L3622`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3622-L3645), [Cap. 18 (`#L5104`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5104-L5272), [Cap. 19 (`#L5273`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5273-L5345), [§21.2 (`#L5462`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5462-L5545), [§25.2.2 (`#L6856`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L6856-L6946), [§25.2.4 (`#L7049`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L7049-L7113).

1. **`getaddrinfo()` ([client.c:43–76](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/client.c#L43-L76), Relazione pag. 15 §4.6.1):** `AF_INET`, `SOCK_STREAM`, ciclo su `res->ai_next` tentando `socket()` + `connect()`, errori con `gai_strerror()`, rilascio con `freeaddrinfo(res)`. Identico a [§21.2 `#L5483-L5503`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5483-L5503).
2. **Menu e pulizia buffer (`scanf` + `getchar()`):** svuotamento fino a `'\n'` o `EOF` per impedire loop infiniti su input non numerico.
3. **`select()` ([client.c:218–373](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/client.c#L218-L373), Relazione pag. 15 §4.6.2):** **Pattern Master Set vs Working Set** ([§18.6 `#L5180`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5180-L5208)) su `STDIN_FILENO` e `sock_fd` con `max_fd + 1` e `timeout = NULL`; gestisce anche `Ctrl+D` (`fgets == NULL`) e chiusura server (`ricevi_messaggio <= 0`, [§18.4 `#L5141`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5137-L5143)).
4. **Segnali (`SIGPIPE`, `SIGINT`, `SIGTERM`, Relazione pag. 15 §4.6.3):** `signal(SIGPIPE, SIG_IGN)`; `sigint_handler` imposta solo `loop = 0` (async-signal-safe, niente `printf`/`send`, coerente con [§12.8 `#L2819`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2817-L2825) e [§14.7 `#L3624`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3622-L3630)). Su `EINTR` da `select()`, esce dal `while (loop)` e invia `MSG_ESCI`.
5. **Display ANSI ([client/display.c](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/display.c), Relazione pag. 5):** `P` rosso `\033[31m`, `O` giallo `\033[33m`, vista $5 \times 5$ blu `\033[34m`, `?` Fog of War, `system("clear")` (§11.9) e `fflush(stdout)`.

### 5.8 Containerizzazione Docker, Namespace, Cgroups e Script Bash

> **Riferimenti:** Relazione PDF pag. 4–5 (§2.4) | [Guida_Completa_LSO.md Cap. 6 (`#L678`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L678-L876), [Cap. 22–24 (`#L5546-L6537`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5546-L6537), [§25.4/25.5 Es. 5 (`#L8062`, `#L8373`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L8062-L8112).

La cartella [docker/](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/docker) rispecchia direttamente il **Cap. 24** della guida:
- **Rete bridge custom `miarete` (§24.3 `#L6208`, §24.5 `#L6300`):** abilita il DNS interno Docker per risolvere `server` (`./bin/client server 8080`).
- **Service `client` senza `container_name` fisso (§24.5 `#L6303`):** consente istanze multiple (`docker compose run -it --rm client`).
- **`depends_on: [server]` (§24.5 `#L6322`):** ordina solo l'avvio, non la readiness della porta TCP (da cui `sleep 1` in `launch_clients.sh`).
- **Bind Mount (`users.txt`, `server.log`, §24.7 `#L6463`):** persiste i file sull'host oltre il ciclo di vita del layer OverlayFS; `touch` in `launch_clients.sh` evita che Docker crei directory al posto dei file.
- **Limiti Cgroups (§23.4, §24.6 `#L6351-L6453`):** `mem_limit: 128m` (OOM Killer), `cpus: 0.5` (50% di 1 core), `pids_limit: 30` (max processi+thread LWP).
- **Dockerfile (`COPY` vs `ADD`, §24.4 `#L6258`):** `COPY` per trasparenza e sicurezza.

---

## 6. Problematiche Affrontate e Risolte Durante lo Sviluppo

| # | Problema Riscontrato | Causa Originaria | Soluzione nel Codice Consegnato | Riferimento Guida LSO |
|---|---|---|---|---|
| 1 | **Client lento bloccava timer e mappe periodiche** | `write()` bloccante in `invia_dati()` saturava il buffer TCP e congelava `timer_thread`. | `send(fd, p, rimanenti, MSG_DONTWAIT)` ([protocol.c:12](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/common/protocol.c#L12)). | [§17.7 (`#L4729`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4720-L4735) |
| 2 | **Data race (TSan) su `partita` e race `MSG_MAPPA_GLOBALE` prima di `MSG_OK`** | Letture fuori lock in `broadcast_mappe_globali`/`timer_thread` e `MSG_OK` inviato dopo unlock. | Tutto sotto `partita.mutex`, incluso `MSG_OK` in `aggiungi_giocatore()` ([game.c:284–288](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c#L284-L288)). | [§15.1–15.2 (`#L3649`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3649-L3693) |
| 3 | **Riuso slot cancellava lo stato di chi era uscito** | Ricerca slot con `!attivo` sovrascriveva `uscito` e `punteggio`. | Ricerca slot con `!partecipante` ([game.c:238](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c#L238)). | Relazione pag. 11 |
| 4 | **Vincitore errato con più usciti** | `trova_vincitore()` non filtrava `uscito == 1` quando `usciti > 1`. | Ramo dedicato su `partita.giocatori[i].uscito` ([game.c:147–156](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c#L147-L156)). | Relazione pag. 13 |
| 5 | **Fine partita non rivalutata alla disconnessione** | Disconnessione dell'ultimo giocatore interno non attivava `tutti_usciti()`. | Check `tutti_usciti()` aggiunto in `rimuovi_giocatore()` ([game.c:309–317](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c#L309-L317)). | Relazione pag. 13 |
| 6 | **Possibile doppio `MSG_FINE_PARTITA`** | Race tra `timer_thread` e uscita ultimo giocatore. | `termina_partita()` idempotente (`0`/`1`) ([game.c:178–185](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c#L178-L185)). | [§15.1 (`#L3649`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3649-L3657) |
| 7 | **Mappa iniziale troppo rivelata e spawn su oggetto** | `scopri_dintorni()` chiamata subito allo spawn; spawn possibile su `O`. | Solo `scoperte[riga][colonna] = 1` + `!oggetti[r][c]` ([game.c:267–281](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c#L267-L281)). | Relazione pag. 12 |
| 8 | **Lista giocatori troncata a 64** | Array fisso `InfoGiocatore[64]` in `Messaggio`. | Flexible Array Member `MessaggioLista` + `malloc` dinamica ([game.c:485](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c#L485), [client.c:323](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/client.c#L323)). | [§9.5 Heap (`#L1432`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L1432-L1449) |
| 9 | **Client rifiutava nomi host (`localhost`)** | Uso di `inet_pton()` invece della risoluzione DNS. | `getaddrinfo()` + `freeaddrinfo()` ([client.c:43–76](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/client.c#L43-L76)). | [§21.2 (`#L5462`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5462-L5507) |
| 10 | **Registrazione preventiva assente** | Primo login creava automaticamente l'utente. | Separati `MSG_ACCESSO (1)` e `MSG_REGISTRAZIONE (5)` (`-4/-5/-6`). | Relazione pag. 14 |
| 11 | **Buffer overflow credenziali (ASan) e `malloc` non controllata** | `%s` senza limite; `*pfd` senza check `NULL`. | `%31s` + `\0`; check `if (!pfd)` ([server.c:236](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c#L236)). | [§10.4 (`#L1649`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L1649-L1682) |
| 12 | **Loop infinito menu e `Ctrl+D` ignorato** | Mancato flush dopo `scanf("%d")` e mancato check `fgets == NULL`. | Flush `getchar()` e `if (fgets(...) == NULL)` ([client.c:93, 245](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/client/client.c#L245)). | [§18.4 EOF (`#L5141`)](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5137-L5143) |
| 13 | **Labirinto con uscite fisse / connettività** | Ostacoli casuali e uscite fisse ai punti medi. | Binary Tree Maze su celle dispari + 4 uscite random dispari. | Relazione pag. 12 |

---

## 7. Banca Domande del Professore e Risposte Modello

### Categoria A — Architettura Generale e Multithreading Server

#### A1. *"Perché avete scelto un server multithread (thread-per-client) invece di `fork()` o `select()` single-thread?"*
*(Rif. [§13 IPC](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2881), [§14.1–14.5](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3242-L3385), [§17.11](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4913-L4941), [§18.6](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5170))*
- **Contro `fork()`:** i processi hanno memoria separata (Copy-on-Write). Per condividere dinamicamente oggetti, stato giocatori e un array ridimensionabile senza limiti con `realloc`, servirebbero `mmap(MAP_SHARED)`, semafori inter-processo e rimappature complesse. I thread POSIX condividono naturalmente lo heap (`CLONE_VM`) e i file descriptor (`CLONE_FILES`), con overhead molto inferiore.
- **Contro `select()` single-thread sul server:** richiederebbe macchine a stati esplicite e buffer parziali per ogni connessione, complicando notevolmente la gestione dei comandi e del timer. Il modello thread-per-client (§17.11) mantiene l'architettura chiara e modulare.

#### A2. *"Perché chiamate `pthread_detach(tid)` subito dopo `pthread_create()`?"*
*(Rif. Relazione pag. 10 §4.1.1 | [§14.4 `#L3302`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3302-L3345), [§17.11 `#L4938`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4930-L4940))*
Di default un thread è **joinable**: alla terminazione trattiene le proprie risorse (analogo a un processo zombie) finché non si chiama `pthread_join()`. Poiché il main thread deve restare sempre bloccato su `accept()`, `pthread_detach()` garantisce il recupero automatico delle risorse alla disconnessione di ciascun client.

#### A3. *"Perché allocate `int *pfd = malloc(sizeof(int))` nel ciclo `accept()` invece di passare `&client_fd`?"*
*(Rif. [§17.11 `#L4934`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4930-L4940), [server.c:50–51, 235–240](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c#L235-L240))*
`pthread_create()` accetta solo un puntatore generico `void *arg` ed è **asincrona**: crea il nuovo thread, lo mette in coda **READY** nello scheduler e **ritorna subito** al `main` senza aspettare che `client_handler` esegua la sua prima riga. Poiché `client_fd` è una variabile locale nello stack frame del `main` (riutilizzata allo stesso indirizzo a ogni iterazione del `while`), passando `&client_fd` si creerebbe una **race condition**:

```text
Tempo   MAIN THREAD (sulla CPU)                        THREAD A (in coda READY)
─────   ───────────────────────────────────────────    ─────────────────────────────
 t=1    client_fd = accept(...) → scrive 4 in 0x7fff00  (non esiste ancora)
 t=2    pthread_create(..., &client_fd)                 Creato! Riceve arg = 0x7fff00
        (passa 0x7fff00 e RITORNA SUBITO)               Ma è ancora in coda READY...
 t=3    pthread_detach(tid);                            ...aspetta il suo turno...
 t=4    Torna in cima al while(1): arriva Client B
        accept() scrive 5 NELLO STESSO 0x7fff00!        ...aspetta il suo turno...
 t=5    ...                                             ORA parte: int fd = *(int *)arg;
                                                        Legge 0x7fff00 → TROVA 5! (4 perso!)
```

Allocando invece `int *pfd = malloc(sizeof(int))` sullo heap (controllando `if (!pfd) { close(client_fd); continue; }` contro fallimenti di `malloc`, e facendo `free(pfd)` se `pthread_create` fallisce), ogni thread riceve un indirizzo heap esclusivo (`0x1000` con `4`, `0x2000` con `5`).

All'ingresso di `client_handler()` ([server.c:50–51](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c#L50-L51)):
```c
int client_fd = *(int *)arg;
free(arg);
```
- **`(int *)arg`** (*cast*): converte il puntatore generico `void *` in `int *` (in C non si può dereferenziare direttamente `void *` perché il compilatore non conosce né il tipo né i byte da leggere).
- **`*(int *)arg`** (*dereferenziazione*): legge l'intero (es. `4`) all'indirizzo sullo heap e lo copia nella variabile locale `client_fd` sullo **stack privato del thread**.
- **`free(arg);`**: libera subito i 4 byte sullo heap per evitare un **memory leak** a ogni connessione. **Non** si può chiamare `free(pfd)` nel `main` subito dopo `pthread_create()` perché causerebbe *use-after-free* se il thread non ha ancora letto `*pfd`. Inoltre `free(arg)` libera solo i 4 byte che trasportavano il numero del descrittore: **non chiude la socket** (che resta aperta fino a `close()` / `rimuovi_giocatore()`).

#### A4. *"Che differenza c'è tra un thread POSIX su Linux e un processo?"*
*(Rif. [§14.3–14.5 LWP `#L3260-L3385`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3260-L3385))*
Linux adotta il modello **1:1** tramite **LWP (Lightweight Processes)** via `clone()`. I thread condividono codice (Text), dati globali (Data/BSS), Heap, file descriptor e disposizioni dei segnali; ciascuno ha **TID, stack, registri CPU, `errno` e maschera segnali (`pthread_sigmask`) privati**. Si monitorano con `ps -eLf` o `top -H` (§14.5 `#L3386`).

#### A5. *"Come rispettate i vincoli della traccia su `stdin`/`stdout`/`stderr` del server e cosa succede a fine partita?"*
Il server non usa né `stdin` né `stdout`; tutti gli eventi vanno su `server.log`, e `stderr` viene usato solo per errori fatali prima dell'entrata in servizio. A fine partita, `partita_finita` passa a `1`, `timer_thread` esce e i client ricevono `MSG_FINE_PARTITA`; il server resta in ascolto rispondendo `MSG_ERRORE ("La partita e' gia' terminata.")` a nuovi accessi.

---

### Categoria B — Sincronizzazione, Mutex, Race Condition e Deadlock

#### B1. *"Quali sono i 3 requisiti della sezione critica e come li garantite?"*
*(Rif. [§15.1–15.2 `#L3649-L3693`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3649-L3693))*
**Mutua esclusione**, **Progresso** e **Attesa limitata**. Garantiti tramite `partita.mutex` (inizializzato dinamicamente con `pthread_mutex_init` in `inizializza_gioco()`) per lo stato globale `partita`, e `log_mutex` (inizializzato staticamente con `PTHREAD_MUTEX_INITIALIZER`) per `server.log`.

#### B2. *"Può esserci deadlock tra `partita.mutex` e `log_mutex`?"*
*(Rif. Relazione pag. 11 §4.2.2)*
**No.** Esiste un ordinamento gerarchico stretto: alcuni percorsi acquisiscono `partita.mutex` e poi chiamano `log_event()` che acquisisce `log_mutex` (`partita.mutex` $\prec$ `log_mutex`). `log_event()` non acquisisce mai `partita.mutex`. Mancando l'attesa circolare, il deadlock è impossibile.

#### B3. *"Nell'esercizio del corso `es_client_merge_ERR.c` (§25.1.3) tenere un mutex durante l'I/O di rete causa deadlock. Nel vostro codice `invia_messaggio()` è dentro `partita.mutex`: non avete lo stesso problema?"*
*(Rif. Relazione pag. 11 | [§25.1.3 `#L6719-L6784`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L6719-L6784), [§17.7 `#L4729`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4720-L4735))*
**No:**
1. In `es_client_merge_ERR.c` il bug è tenere il mutex durante una **`recvfrom()` bloccante**; nel nostro server la **`read()` (`ricevi_messaggio`) è sempre fuori mutex**!
2. Gli invii sotto `partita.mutex` usano `send(..., MSG_DONTWAIT)` (**non bloccante**), quindi il thread non resta mai sospeso con il lock in mano. In cambio, tenere il mutex durante `send` garantisce: (a) invii serializzati sullo stesso socket tra `client_handler` e `timer_thread`, (b) protezione contro `close(fd)`/riuso `fd` durante l'invio, (c) invio di `MSG_OK` sempre precedente a qualsiasi `MSG_MAPPA_GLOBALE` del timer. *(Per il trade-off di `MSG_DONTWAIT`, vedi **H1**.)*

#### B4. *"Che differenza c'è tra `PTHREAD_MUTEX_NORMAL`, `ERRORCHECK` e `RECURSIVE`, e che bug c'è in `es2_2_ERR.c`?"*
*(Rif. [§15.2 `#L3695-L3727`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3695-L3727), [§25.1.2 `#L6654`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L6654))*
- `NORMAL` (default): doppio lock dallo stesso thread → **self-deadlock** (bug di `es2_2_ERR.c`); unlock da non-proprietario → comportamento indefinito (ownership POSIX).
- `ERRORCHECK`: doppio lock → `EDEADLK`; unlock da non-proprietario → `EPERM`.
- `RECURSIVE`: incrementa un contatore e richiede pari numero di `unlock()`.
- I lock usano istruzioni hardware atomiche (**Test-and-Set**, **Swap**, **CAS**); a differenza degli spinlock, i mutex sospendono il thread senza busy waiting.

#### B5. *"Come evitate race tra `broadcast_mappe_globali()` e `realloc()`, e come evitate il doppio invio di `MSG_FINE_PARTITA`?"*
- `broadcast_mappe_globali()` legge solo `n = partita.num_giocatori` sotto mutex e non dereferenzia mai `partita.giocatori` fuori lock; ogni `invia_mappa_globale(i)` riacquisisce il mutex, controlla `p->attivo` e legge lo slot in sicurezza (`num_giocatori` è monotono crescente).
- `termina_partita()` (Relazione pag. 13) è idempotente sotto mutex: restituisce `1` solo al primo thread che imposta `partita_finita = 1`, impedendo doppi `broadcast_fine_partita()`.

---

### Categoria C — Socket TCP, Networking e Protocollo Applicativo

#### C1. *"Che differenza c'è tra `inet_pton()` e `htonl()` / `ntohl()`?"*
*(Rif. [Focus §17.3 `#L4459-L4506`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4459-L4506))*
- **`inet_pton()`** converte una **stringa testuale ASCII** (es. `"127.0.0.1"`) in un indirizzo binario IP a 32 bit **già in Network Byte Order** (non va passato a `htonl()`).
- **`htonl()` / `htons()` / `ntohl()` / `ntohs()`** convertono **interi binari** tra Host Byte Order (Little-Endian su x86_64) e Network Byte Order (Big-Endian), come facciamo con `htons(port)` e `htonl(INADDR_ANY)`.

#### C2. *"A cosa servono `SO_REUSEADDR` e `backlog` di `listen()`? Quali altre opzioni `setsockopt()` esistono?"*
*(Rif. Relazione pag. 10 §4.1.2 | [§17.2 `#L4376`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4376), [§17.12 `#L4942-L5000`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4942-L5000))*
- `SO_REUSEADDR` (prima della `bind()`) permette di riavviare subito il server sulla stessa porta anche in stato `TIME_WAIT`.
- `backlog` (`16`) è la coda massima di connessioni TCP completate in attesa di `accept()`, non il limite di utenti connessi.
- Altre opzioni del corso: `SO_REUSEPORT`, `SO_RCVTIMEO`/`SO_SNDTIMEO`, `SO_KEEPALIVE`, `SO_LINGER`, `SO_SNDBUF`/`SO_RCVBUF`, `SO_BROADCAST`, `IP_ADD_MEMBERSHIP`.

#### C3. *"Perché servono `invia_dati()` e `ricevi_dati()` in ciclo `while` su TCP, mentre su UDP no?"*
*(Rif. Relazione pag. 9 §3.4 | [§17.10 `#L4908-L4911`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4908-L4911), [§17.14 `#L5012-L5045`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5012-L5045))*
TCP (`SOCK_STREAM`) è **byte-stream**: `read()`/`send()` possono restituire trasferimenti parziali (*short read* / *short write*) o essere interrotte da `EINTR` (pattern `recv_all`/`send_all`, più `read() == 0` per EOF). UDP (`SOCK_DGRAM`) è **record-oriented** (datagrammi atomici, troncamento silenzioso se il buffer è corto, `addrlen` Value-Result).

#### C4. *"Perché `MSG_DONTWAIT` su `send()` invece di `O_NONBLOCK` via `fcntl()`?"*
*(Rif. [§17.7 `#L4729`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4720-L4735), [§17.13 `#L5002`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5002-L5010))*
`fcntl(..., O_NONBLOCK)` renderebbe non bloccante anche `read()` in `client_handler` (che fallirebbe subito con `EAGAIN`); `MSG_DONTWAIT` rende non bloccante **solo la singola `send()`**, mantenendo `read()` bloccante.

#### C5. *"Come trasmettete `MSG_LISTA` senza limite di utenti?"*
*(Rif. Relazione pag. 9 §3.4.1)*
Con `MessaggioLista` (Flexible Array Member `InfoGiocatore lista[]`): il server conta gli attivi (`totale`), alloca `sizeof(MessaggioLista) + totale * sizeof(InfoGiocatore)`, invia tutto in blocco sotto `partita.mutex` e fa `free(ml)`. Il client legge `Messaggio`, alloca `num_giocatori * sizeof(InfoGiocatore)`, legge i dati con `ricevi_dati()`, stampa e fa `free(lista)`.

#### C6. *"Perché `getaddrinfo()` invece di `inet_pton()` o `gethostbyname()`?"*
*(Rif. Relazione pag. 4, 15 §4.6.1 | [§21.2 `#L5462-L5507`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5462-L5507))*
`inet_pton()` non risolve nomi simbolici (`localhost`, `server`); `gethostbyname()` è deprecata e non thread-safe. `getaddrinfo()` risolve sia IP numerici sia nomi DNS/`/etc/hosts`, fornisce una lista concatenata `addrinfo` pronta per `socket()`/`connect()`, traduce gli errori con `gai_strerror()` e si libera con `freeaddrinfo()`.

---

### Categoria D — Client, `select()`, Segnali e `system()`

#### D1. *"Come funziona `select()` nel client? Perché `master_set` / `read_set` e `max_fd + 1`?"*
*(Rif. Relazione pag. 15 §4.6.2 | [Cap. 18 `#L5104-L5272`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5104-L5272), [§25.2.2 `#L6856`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L6856-L6946))*
- Permette a un solo thread di attendere simultaneamente tastiera (`STDIN_FILENO`) e socket (`sock_fd`), ricevendo mappe globali e fine partita senza restare bloccato su `fgets()`.
- **Master Set vs Working Set (§18.6):** `select()` modifica distruttivamente `read_set` in-place; ricopiando `read_set = master_set` a ogni giro preserviamo l'insieme completo.
- **`max_fd + 1`:** numero di bit da controllare (`0..max_fd`).
- **Pronto in lettura (§18.4):** dati disponibili, **oppure EOF** (`Ctrl+D` / peer chiuso), oppure errore. Limite `FD_SETSIZE = 1024` (vs `poll`/`epoll`), irrilevante qui con 2 soli fd.

#### D2. *"Come gestite `SIGPIPE`, `SIGINT` e `EINTR`? Quali sono i 4 problemi di `signal()` risolti da `sigaction()`?"*
*(Rif. Relazione pag. 15 §4.6.3 | [§12.8 `#L2757-L2788`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2757-L2788), [§14.7 `#L3622`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3622-L3645), [Cap. 19 `#L5273-L5345`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5273-L5345))*
- **`SIGPIPE` (§19.2):** ignorato con `signal(SIGPIPE, SIG_IGN)` (alternativa Linux: `MSG_NOSIGNAL`), così `send()` su socket chiuso restituisce `-1` con `EPIPE` invece di terminare il processo.
- **`SIGINT`/`SIGTERM`:** `sigint_handler` imposta solo `loop = 0` (async-signal-safe). `select()` ritorna `-1` con `EINTR` (anche con `SA_RESTART`, su Linux `select()` non viene riavviata automaticamente, §19.1 `#L5289`), il loop termina e invia `MSG_ESCI`.
- **I 4 problemi di `signal()` risolti da `sigaction()` (§12.8 `#L2767`):** (1) reset one-shot a `SIG_DFL` su System V, (2) mascheramento atomico con `sa_mask`, (3) controllo di `SA_RESTART` vs `EINTR`, (4) metadati con `SA_SIGINFO`.

#### D3. *"Cosa fa internamente `system("clear")`?"*
*(Rif. [§11.9 `#L2257-L2352`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2257-L2352))*
Incapsula `fork()` + `execl("/bin/sh", "sh", "-c", "clear", NULL)` + `waitpid()` (riprovando su `EINTR`). Crea quindi due processi (shell + `clear`); alternativa senza `fork`: sequenza ANSI `printf("\033[2J\033[H");`.

---

### Categoria E — I/O di Basso Livello, File, Logging e Autenticazione

#### E1. *"Perché in `log.c` usate `open()`/`write()` invece di `fopen()`/`fprintf()`, e cosa significa `0644`?"*
*(Rif. Relazione pag. 14 §4.5.2 | [§2.8 `#L275-L312`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L275-L312), [§10.1–10.2 `#L1472-L1585`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L1472-L1585))*
`open()`/`write()` sono unbuffered in user-space (nessuna riga persa nel buffer `FILE*` in caso di crash) e `O_APPEND` sposta atomicamente l'offset a fine file nel kernel. `0644` è ottale (`rw-r--r--`), applicato come `0644 & ~umask` solo alla creazione con `O_CREAT`. `log_mutex` serializza sia `write()` sia `localtime()` (non thread-safe; alternativa `localtime_r`).

#### E2. *"Come gestite l'accesso concorrente a `users.txt`?"*
*(Rif. Relazione pag. 14 §4.5.1)*
`autentica_utente()` è chiamata solo dentro `aggiungi_giocatore()` sotto `partita.mutex`: accessi concorrenti di login/registrazione sono serializzati, `fscanf("%31s %31s")` evita overflow e `fflush(f)` + `fclose(f)` garantiscono la persistenza.

---

### Categoria F — Logica di Gioco, Algoritmi e Casi Limite

#### F1. *"Come garantite che le 4 uscite e i 15 oggetti siano sempre raggiungibili?"*
*(Rif. Relazione pag. 12 §4.3.1)*
Il **Binary Tree Maze** apre tutte le celle `(dispari, dispari)` e le collega verso nord o ovest creando un unico **spanning tree** connesso. Le 4 uscite sono collocate sui 4 bordi esclusivamente su coordinate dispari, quindi ognuna è adiacente a un corridoio aperto dell'albero.

#### F2. *"Perché `realloc` con raddoppio e perché i thread salvano `indice_giocatore` invece di `Giocatore *`?"*
*(Rif. Relazione pag. 11 §4.2.1)*
Il raddoppio (`8 → 16 → 32 → ...`) offre costo ammortizzato $O(1)$ senza limiti a priori (con puntatore temporaneo `nuovi_giocatori` per gestire fallimenti). Salvare l'indice intero impedisce *dangling pointer* se `realloc` sposta l'array in memoria: ogni accesso ricava `&partita.giocatori[indice]` sotto mutex.

#### F3. *"Come funzionano raccolta concorrente di un oggetto, stato `uscito` e `trova_vincitore()`?"*
*(Rif. Relazione pag. 12–13 §4.3–4.4)*
La raccolta (`oggetti[r][c] = 0; p->punteggio++`) è atomica sotto `partita.mutex`. Chi esce resta `uscito = 1` (il server ignora altri movimenti, il client mostra la schermata d'attesa finché arriva `MSG_FINE_PARTITA` o `q`, e il suo slot non viene riusato). `trova_vincitore()` gestisce i 3 casi della traccia (1 uscito; $>1$ usciti → max tra usciti; 0 usciti → max tra tutti i partecipanti; parità → primo slot).

---

### Categoria G — Docker, Namespace, Cgroups e Virtualizzazione

*(Rif. Relazione pag. 4–5 §2.4 | [Cap. 22–24 `#L5546-L6537`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5546-L6537), [§25.4/25.5 Es. 5 `#L8062`, `#L8373`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L8062-L8112))*

#### G1. *"Differenza tra VM e container Docker, e quali meccanismi Linux usa Docker?"*
Una **VM** virtualizza l'hardware tramite Hypervisor (Tipo 1 bare-metal es. KVM, Tipo 2 hosted es. VirtualBox/VMware) ed esegue un intero OS guest con un proprio kernel (§22.3, §22.7). Un **container Docker** (`dockerd` → `containerd` → `shim` → `runc`, §24.1) condivide il kernel Linux dell'host isolando i processi con **Namespaces** (`PID`, `UTS`, `NET`, `MNT`, `IPC`, `USER`, §23.2), **Cgroups v2** (`memory.max`, `cpu.max`, `pids.max`, §23.4) e **OverlayFS** (layer RO condivisi + layer RW effimero, §23.5).

#### G2. *"Nel `docker-compose.yml`: perché la rete `miarete`, niente `container_name` sul client, `depends_on`, bind-mount e limiti risorse?"*
- **`miarete` (§24.3 `#L6219`):** rete bridge custom che abilita il DNS interno (`./bin/client server 8080`).
- **Niente `container_name` sul client (§24.5 `#L6303`):** permette di lanciare più client contemporanei.
- **`depends_on` (§24.5 `#L6322`):** ordina l'avvio ma non attende la `listen()` TCP (da cui `sleep 1` in `launch_clients.sh`; in produzione `healthcheck`).
- **Bind Mount vs Named Volume (§24.7 `#L6461`):** monta `users.txt` e `server.log` dall'host per persistenza e ispezione immediata (`touch` nello script evita che Docker crei directory).
- **Cgroups (§24.6 `#L6351`):** `mem_limit: 128m` (OOM Killer `OOMKilled: true`), `cpus: 0.5` (50% core), `pids_limit: 30` (processi+thread LWP; oltre il limite `pthread_create()` ritorna `EAGAIN` come in `test_pid.c` `#L6424`, gestito da `server.c:243` senza crash!).

#### G3. *"Differenza tra `COPY` e `ADD` nel Dockerfile, e tra `COPY` e `docker cp`?"*
*(Rif. [§24.4 `#L6255-L6276`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L6255-L6276))*
`COPY` copia in modo trasparente file locali dal build context (best practice); `ADD` estrae automaticamente archivi `.tar`/`.tar.gz` e scarica URL remoti. `COPY` opera a **build-time** (crea un layer immutabile), `docker cp` a **runtime** sul layer scrivibile del container.

---

### Categoria H — Domande Critiche / "Trabocchetto" su Codice e Relazione PDF

> [!CAUTION]
> **Come difendersi da 30 e lode:** Riconosci con lucidità tecnica ogni compromesso (alcuni li avete già dichiarati onestamente nella Relazione!), motiva perché nel contesto d'esame è coerente e indica la soluzione da produzione.

| # | Domanda Critica del Professore | Risposta Onesta e Soluzione da Produzione |
|---|---|---|
| **H1** | *"A pag. 9 della Relazione scrivete che con `MSG_DONTWAIT`, se il buffer è pieno, `invia_dati()` torna errore anche dopo invio parziale: non desincronizzate quel client?"* | **Sì**, lo abbiamo esplicitato proprio per trasparenza a pag. 9: se il send buffer si satura a metà di 1104 byte, `send` ritorna `EAGAIN` e i chiamanti non chiudono subito il socket. Soluzioni da produzione: (1) chiudere subito il client lento su `invia_dati() < 0` con `EAGAIN`; oppure (2) **coda per-client + thread sender dedicato** (o `poll(POLLOUT)` con buffer parziale). |
| **H2** | *"Inviate `struct Messaggio` grezza senza `htonl`/`ntohl` (contrariamente a §17.8): che succede tra macchine con ABI/endianness diversi?"* | Funziona su macchine Linux omogenee (x86_64/ARM64 little-endian con stesso `gcc`, `sizeof(int)=4`, padding 3+2 B). Tra architetture eterogenee (es. Big-Endian vs Little-Endian) gli `int` verrebbero invertiti. Per portabilità completa (§17.8 `#L4736`): `uint32_t` + `htonl()`/`ntohl()` sui soli campi multibyte (mai sui `char`/stringhe!) e serializzazione **Header+Payload (TLV)**. |
| **H3** | *"A pag. 15 della Relazione mostrate `static int loop = 1;` invece di `volatile sig_atomic_t`, e `signal()` invece di `sigaction()`."* | Rigorosamente POSIX richiede `static volatile sig_atomic_t loop = 1;` (evita caching in registro con `-O2` e garantisce atomicità) e `sigaction()` (§12.8). Qui funziona perché compiliamo senza `-O2` (`-g`), `select()` fa da barriera e su Linux `select()` restituisce sempre `EINTR` anche con `SA_RESTART` (§19.1 `#L5289`). |
| **H4** | *"A pag. 14 (`log.c`), `write(log_fd, log_line, n)` non controlla se `snprintf` supera 512 byte!"* | Vero: `snprintf` ritorna i byte che *avrebbe* scritto. Oggi tutti i chiamanti passano `log_buf[128]` o stringhe corte (`n < 160 < 512`), ma la forma difensiva clamperebbe `len = (n >= (int)sizeof(log_line)) ? sizeof(log_line) - 1 : n` verificando `n > 0`. |
| **H5** | *"`atoi()` accetta porte come `5200abc`."* | Vero: in produzione si usa `strtol(argv[1], &endptr, 10)` verificando `errno == 0`, `*endptr == '\0'` e range `1..65535`. |
| **H6** | *"Se un client si connette e chiude prima del login, non loggate l'IP come nell'esempio della traccia."* | Logghiamo il nickname in login/registrazione (anche falliti), ma `server.c:221–224` raccoglie già `client_addr` in `accept()`, quindi basterebbe una riga con `inet_ntop()` + `log_event()` subito dopo `accept()` per registrare anche connessioni pre-auth. |
| **H7** | *"Che succede se un utente si riconnette nella stessa partita? E se l'ultimo giocatore si scollega con `q` senza uscire?"* | Alla riconnessione occupa un nuovo slot `!partecipante` con punteggio 0 (alternativa: riagganciare il vecchio slot per nickname). Se l'ultimo giocatore interno si scollega, `tutti_usciti()` ritorna `1` e conclude subito la partita (come documentato esplicitamente a pag. 13 della Relazione); in alternativa si potrebbe richiedere almeno un `uscito == 1`. |
| **H8** | *"Nel client usate `sleep(1)` su `MSG_MAPPA_GLOBALE`, `strcmp(msg.testo, ...)` per capire l'uscita e `system("clear")`."* | `sleep(1)` permette all'utente di leggere la mappa globale prima della vista locale (i pacchetti restano nel buffer TCP del kernel); in un refactoring si aggiungerebbe un flag `int uscito` in `Messaggio` e si sostituirebbe `system("clear")` con `\033[2J\033[H` (evitando `fork`+`exec`). |
| **H9** | *"Nel `Makefile` mancano gli header nelle dipendenze e `users.txt` ha password in chiaro."* | Nel `Makefile` basterebbe aggiungere gli `.h` (o `-MMD -MP`). Le password sono in chiaro per rispettare il vincolo *"solo libc e syscall UNIX"* senza dipendenze crypto esterne; in produzione servirebbero hash con salt (`crypt`/Argon2) e TLS. |
| **H10** | *"A pag. 7 della Relazione scrivete '12 codici messaggio' ma la Tabella 3 ne ha 11 (e a pag. 6 c'è `/` su `MSG_ERRORE`)."* | Piccolo refuso editoriale nella relazione dopo aver rimosso l'inutilizzato `MSG_NOTIFICA` nell'ultimo refactoring del codice; i codici effettivi del protocollo sono **11** (5 C→S e 6 S→C) e nel file `common/protocol.h` il codice è completamente pulito e compila a 0 warning. |

---

### Categoria I — Domande di Teoria Generale LSO e Corpus Cap. 25

| Argomento (`Guida_Completa_LSO.md`) | Domanda Tipica del Prof. Finzi | Risposta Concisa e Precisa |
|---|---|---|
| **3 Tabelle Kernel & `dup2` ([§10.5–10.6 `#L1683`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L1683-L1742))** | *"Cosa condividono due fd dopo `dup2()` o `fork()`?"* | Le 3 tabelle sono *Process FD Table*, *Open File Table* (offset + status flags es. `O_APPEND`) e *Inode Table*. Sia `dup2()` sia `fork()` puntano alla **stessa Open File Description** → condividono offset e status flags; due `open()` distinte hanno invece offset indipendenti. |
| **Zombie, Orfani & `SIGCHLD` ([§11.5–11.6 `#L2018`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2018-L2083), [§17.15 `#L5047`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5047-L5083))** | *"Come si evitano gli zombie in un server `fork()`?"* | Handler `SIGCHLD` con `sigaction` (`SA_RESTART`) che esegue `while (waitpid(-1, NULL, WNOHANG) > 0) {}` per raccogliere tutti i figli terminati (i segnali standard non si accodano). Gli **orfani** vengono adottati dal PID 1 o subreaper (§23.3 `#L5775`). |
| **`exit()` vs `_exit()` ([§11.4 `#L2003`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2003-L2017))** | *"Perché nel figlio dopo `fork()` si usa `_exit()` e non `exit()`?"* | `exit()` svuota i buffer `stdio` ereditati dal padre (causando stampe duplicate) ed esegue gli `atexit` handler; `_exit()` termina subito nel kernel senza flush `stdio`. |
| **Condition Variable & Spurious Wakeup ([§15.3 `#L3729`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3729-L3858), [§25.1.1 `#L6552`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L6552-L6652))** | *"Perché `es_cond_wait_if_ERR.c` è sbagliato?"* | `pthread_cond_wait(&c, &m)` va **sempre in un `while (!cond)`** (mai `if`) per gestire gli **spurious wakeup** e il caso in cui un altro thread invalidi la condizione prima della riacquisizione atomica del mutex. |
| **Mutex vs Semaforo ([§15.2 vs §15.4 `#L3943`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3943-L4007))** | *"Differenza tra mutex e semaforo binario?"* | Il **mutex** ha **ownership** (solo chi fa `lock` può fare `unlock`; mutua esclusione). Il **semaforo** (`sem_wait`/`sem_post`) è un contatore senza ownership: un thread può fare `wait` e un altro `post` (segnalazione o concorrenza limitata a $K$ thread, es. Prova PA Quesito 3 `#L7568`). |
| **Segnali nei Thread ([§12.9 `#L2858`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2858-L2879))** | *"Come funzionano i segnali in un processo multithread?"* | Disposizioni condivise dal processo; maschera individuale per thread (`pthread_sigmask`, mai `sigprocmask`). Pattern consigliato: mascherare prima di creare i worker e usare `sigwait()` in un thread dedicato. |
| **Fork + Thread ([§12.9 `#L2875`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2875-L2877), [§25.4 Es. 3 `#L7887`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L7887-L7985))** | *"Cosa succede se un programma multithread chiama `fork()`?"* | Nel figlio sopravvive solo il thread chiamante, ma i mutex bloccati da altri thread scomparsi restano bloccati: prima di `exec()` solo funzioni async-signal-safe. `exec()` da qualunque thread sostituisce l'intero processo terminando tutti gli altri thread. |
| **Morte di PID 1 in Container ([§25.4 Es. 5d `#L8105`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L8105-L8112))** | *"Cosa succede se termina `PID 1` in un container Docker?"* | Termina il PID namespace del container: il kernel invia `SIGKILL` a tutti gli altri processi del container e lo arresta (`Exited`). |

---

## 8. Guida Pratica alla Demo Live su Due Macchine

*(Comandi diagnostici da [§21.1 `#L5446`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5446-L5461) e Relazione pag. 3–5)*

1. **Compilazione pulita su entrambe le macchine:**
   ```bash
   cd labirinto && make clean && make
   ```
2. **Trovare IP del server e verificare ascolto:**
   ```bash
   ip a                 # oppure: hostname -I
   ss -tlnp | grep 5200 # verifica socket TCP in ascolto dopo l'avvio
   ```
3. **Avvio Server (Terminale 1) + Log Live (Terminale 2 sulla macchina server):**
   ```bash
   ./bin/server 5200 180 15
   # In un secondo terminale:
   tail -f server.log
   ```
   *(Fai notare che il terminale del server ha 0 output su `stdout`.)*
4. **Avvio Client (dalla seconda macchina e/o altri terminali):**
   ```bash
   ./bin/client <IP_O_HOSTNAME_SERVER> 5200
   ```
5. **Percorso demo in 3 minuti:**
   - Accesso con utente inesistente → `MSG_ERRORE` + riga su `server.log`.
   - Registrazione `test1` → `users.txt` aggiornato; tentativo di doppio login con `test1` → `Nickname gia' connesso`.
   - Login riuscito → mappa globale iniziale con **1 sola cella visibile** (`P`).
   - Movimento (`w`/`a`/`s`/`d`) → vista $5 \times 5$ permanente, rimbalzo su `#`, raccolta `O` (+1 punto, log evento, rimozione globale).
   - Connessione `test2` → comando `l` mostra lista dinamica; fermo al prompt per 15 s → arrivo automatico della mappa globale (dimostra `select()` + `timer_thread`).
   - Uscita con `Ctrl+C` (dimostra `SIGINT` → `MSG_ESCI`) e raggiungimento di `E` → `MSG_FINE_PARTITA` con vincitore.
   - *(Opzionale Docker)*: `cd docker && ./launch_clients.sh 0 2`, poi `docker ps`, `docker network inspect docker_miarete`, `docker stats --no-stream`.

---

## 9. Cheat Sheet Pre-Esame (Numeri Chiave e Tabella System Call)

### Numeri Chiave del Progetto

| Parametro | Valore | File |
|---|---|---|
| Mappa / Vista locale | `21 × 41` / `5 × 5` (`RAGGIO_VISIBILITA = 2`) | [protocol.h:7–10](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/common/protocol.h#L7-L10) |
| Uscite / Oggetti | `4` uscite (1 per lato, coord. dispari) / `15` oggetti | [game.c:36–53](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c#L36-L53) |
| Buffer / Opcode | `MAX_NICK=32`, `MAX_PASS=32`, `MAX_TESTO=128` / **11** opcode (`1..5`, `10..15`) | [protocol.h:21–37](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/common/protocol.h#L21-L37) |
| Dimensioni struct | `Messaggio = 1104 B`, `InfoGiocatore = 40 B` | [protocol.h:40–62](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/common/protocol.h#L40-L62) |
| Default Server | `timeout = 180 s`, `intervallo = 20 s`, `backlog = 16` | [server.c:16–17, 40](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/server.c#L16-L17) |
| Array giocatori | Capacità iniziale `8`, raddoppio (`* 2`) con `realloc` | [game.c:246–250](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/game.c#L246-L250) |
| Permessi log | `0644` (`O_WRONLY \| O_CREAT \| O_APPEND`) | [log.c:13](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/server/log.c#L13) |
| Limiti Docker server | `mem_limit: 128m`, `cpus: 0.5`, `pids_limit: 30` | [docker-compose.yml:14–16](file:///home/paolo/Scrivania/Universita/LSO/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo%20(1)/Progetto_LSO_TracciaA_ZapparellaGiovanni_TedescoPaolo/labirinto/docker/docker-compose.yml#L14-L16) |

### Tutte le System Call e Primitive POSIX Usate (con Riferimento a `Guida_Completa_LSO.md`)

| Primitiva / Syscall | Header | Dove la usiamo | Rif. `Guida_Completa_LSO.md` | Comportamento & Errore |
|---|---|---|---|---|
| `socket()` | `<sys/socket.h>` | `server.c`, `client.c` | [§17.2 `#L4359`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4359) | Crea endpoint TCP (`AF_INET, SOCK_STREAM, 0`). `-1` su errore. |
| `setsockopt()` | `<sys/socket.h>` | `server.c` | [§17.12 `#L4942`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4942) | Imposta `SO_REUSEADDR` (riavvio in `TIME_WAIT`). `-1` su errore. |
| `bind()` / `listen()` | `<sys/socket.h>` | `server.c` | [§17.2 `#L4367`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4367) | Associa `INADDR_ANY:port` e attiva coda `backlog=16`. `-1` su errore. |
| `accept()` / `connect()` | `<sys/socket.h>` | `server.c`, `client.c` | [§17.2 `#L4385`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4385) | Estrae nuovo `client_fd` / avvia 3-way handshake TCP. `-1` (`EINTR`). |
| `getaddrinfo()` / `freeaddrinfo()` | `<netdb.h>` | `client.c` | [§21.2 `#L5462`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5462) | Risolve host o IP; `0` ok, errori via `gai_strerror()`. |
| `htons()` / `htonl()` | `<arpa/inet.h>` | `server.c` | [§17.3 `#L4411`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4411) | Converte 16/32 bit da Host a Network Byte Order (Big-Endian). |
| `send(..., MSG_DONTWAIT)` | `<sys/socket.h>` | `protocol.c` | [§17.7 `#L4720`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L4720) | Invio non bloccante su socket. `-1` (`EAGAIN`/`EPIPE`/`EINTR`). |
| `read()` / `close()` | `<unistd.h>` | `protocol.c`, `game.c`, `client.c` | [§10.2 `#L1537`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L1537) | Lettura stream (`0` = EOF, `-1` = errore/`EINTR`) e chiusura fd. |
| `select()` + `FD_*` | `<sys/select.h>` | `client.c` | [Cap. 18 `#L5104`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5104) | Multiplexing `STDIN_FILENO` e `sock_fd` (Master Set vs Working Set). |
| `open()` / `write()` | `<fcntl.h>`, `<unistd.h>` | `log.c` | [§10.2 `#L1484`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L1484) | I/O unbuffered su `server.log` (`O_WRONLY\|O_CREAT\|O_APPEND`, `0644`). |
| `pthread_create()` / `pthread_detach()` | `<pthread.h>` | `server.c` | [§14.4 `#L3270`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3270) | Crea thread LWP e abilita rilascio automatico risorse. `0` ok. |
| `pthread_mutex_init` / `lock` / `unlock` | `<pthread.h>` | `game.c`, `server.c`, `log.c` | [§15.2 `#L3658`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L3658) | Mutua esclusione su `partita` e `server.log`. |
| `signal()` | `<signal.h>` | `server.c`, `client.c` | [§12.4 `#L2590`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2590), [§19.2 `#L5316`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L5316) | Ignora `SIGPIPE` (`SIG_IGN`), cattura `SIGINT`/`SIGTERM`. |
| `system()` | `<stdlib.h>` | `client.c`, `display.c` | [§11.9 `#L2257`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L2257) | Pulizia schermo (`fork` + `execl("/bin/sh", ...)` + `waitpid`). |
| `malloc()` / `realloc()` / `free()` | `<stdlib.h>` | `server.c`, `game.c`, `client.c` | [§9.5 `#L1432`](file:///home/paolo/Scrivania/Universita/LSO/Materiale/Appunti/Guida_Completa_LSO.md#L1432) | Gestione dinamica Heap per `pfd`, array `giocatori`, `MessaggioLista`. |
