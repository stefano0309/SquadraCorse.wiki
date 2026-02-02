# 🏗️ Architettura del Sistema

Il software è strutturato per essere un'interfaccia modulare tra l'hardware di input (volanti/joystick) e il sistema di controllo del veicolo. La logica è suddivisa in tre componenti principali che separano l'esecuzione, la gestione degli oggetti e le funzioni di utilità.

## 🧱 Struttura Modulare

### 1. Entry Point (`main.py`)

È il file più semplice del progetto. Ha il solo compito di inizializzare la classe `Volante` e far partire il ciclo di esecuzione principale.

* **Classe istanziata:** `Volante()`
* **Metodo chiamato:** `run()`

### 2. Core Logic (`src/obj.py`)

Contiene la classe principale `Volante`, che agisce come **State Machine** (Macchina a Stati) dell'applicazione. Gestisce:

* **Inizializzazione Hardware:** Configura `pygame.joystick` e verifica la presenza di controller.
* **Gestione Stati:** Monitora se l'app è in modalità `start` (guida), `settings` (configurazione) o `retromarcia`.
* **Event Loop:** Un ciclo `while` che smista gli eventi provenienti dal controller a tre gestori specifici:
* `gestioneBottoni`: Esegue azioni immediate (es. cambio stato retro, apertura menu).
* `gestioneAssi`: Legge i valori analogici di sterzo, acceleratore e freno.
* `gestioneUscite`: Gestisce la chiusura sicura del programma.



### 3. Utility Tools (`src/utils.py`)

Un modulo di supporto che contiene funzioni pure e strumenti per l'interfaccia utente (UI) e la persistenza dei dati:

* **Configurazione Guidata:** `buttonMap` permette di mappare i tasti fisici del controller alle funzioni logiche (START, EXIT, ecc.) salvandoli in `config.json`.
* **Rendering UI:** Funzioni come `drawMenu` e `drawSettings` gestiscono la visualizzazione testuale colorata in console tramite `colorama`.
* **Normalizzazione:** Funzioni come `settingOption` gestiscono la logica per incrementare o decrementare i parametri (velocità/angolo) usando gli assi del volante.

---

## 🔄 Flusso dei Dati (Data Flow)

Il sistema opera seguendo questo flusso logico:

1. **Caricamento Mappa:** All'avvio, il sistema legge `config.json`. Se manca, avvia una procedura di input interattiva in console.
2. **Campionamento Input:** Tramite `pygame.event.get()`, il sistema cattura ogni movimento fisico.
3. **Processamento:**
* I valori degli assi vengono catturati tramite `self.js.get_axis()`.
* I dati vengono arrotondati a due cifre decimali (es: `0.85`).


4. **Packaging:** I dati di sterzo, acceleratore e freno vengono impacchettati in un dizionario Python (`self.data`) e convertiti in una stringa **JSON**.
5. **Output:** Attualmente, la funzione `showInfo` stampa i dati a video, pronta per essere estesa con un modulo di trasmissione (TCP/UDP).

---

## 🛠️ Dettagli Tecnici e Stati

Il programma si comporta diversamente in base agli attributi della classe `Volante`:

| Stato (`bool`) | Comportamento |
| --- | --- |
| `start == True` | Il veicolo è attivo. Gli input degli assi vengono processati per l'invio dati. |
| `settings == True` | Gli input del controller navigano nel menu e modificano i parametri `velocity` e `angle`. |
| `retromarcia == True` | Flag dedicato per segnalare al veicolo l'inversione della polarità dei motori. |

---

## 📋 Requisiti del File di Configurazione

Il file `config.json` generato ha la seguente struttura:

```json
{
    "button": {
        "START": 12,
        "EXIT": 5,
        ...
    },
    "axis": {
        "STEERING": 0,
        "ACCELERATOR": 5,
        "BRAKE": 1
    }
}

```

---

**[[Home]]** | **[[Installazione]]**

