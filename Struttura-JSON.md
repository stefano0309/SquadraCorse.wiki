# 📄 Struttura del File config.json

Il file `config.json` viene generato automaticamente al primo avvio del software o tramite il comando "Reset mappatura tasti" nel menu impostazioni. Questo file permette di rendere l'applicazione indipendente dal modello di volante utilizzato.

## 🏗️ Schema del File

Il file è composto da un unico oggetto JSON che contiene due macro-categorie: `button` e `axis`.

```json
{
    "button": {
        "START": "12",
        "EXIT": "5",
        "SETTINGS": "3",
        "UP": "0",
        "DOWN": "1",
        "SELECT": "4",
        "RETRO_ON": "9",
        "RETRO_OFF": "8"
    },
    "axis": {
        "STEERING": "0",
        "ACCELERATOR": "5",
        "BRAKE": "1"
    }
}

```

---

## 🔍 Descrizione dei Campi

### 1. Sezione `button`

Mappa gli ID numerici dei pulsanti fisici del controller alle funzioni logiche del programma.

| Chiave | Funzione Logica |
| --- | --- |
| `START` | Avvia o ferma l'invio dei dati al veicolo. |
| `EXIT` | Esce dall'applicazione o torna al menu precedente. |
| `SETTINGS` | Apre il menu di configurazione (Velocità/Angolo). |
| `UP` / `DOWN` | Navigazione tra le voci del menu. |
| `SELECT` | Conferma la selezione di un'opzione. |
| `RETRO_ON` / `OFF` | Gestisce l'attivazione e la disattivazione della retromarcia. |

### 2. Sezione `axis`

Mappa gli ID degli assi analogici (potenziometri) del controller.

| Chiave | Valore Atteso | Range di Output |
| --- | --- | --- |
| `STEERING` | Asse del volante (Rotazione). | `-1.0` (SX) a `1.0` (DX) |
| `ACCELERATOR` | Pedale dell'acceleratore. | `-1.0` (Rilasciato) a `1.0` (Premuto) |
| `BRAKE` | Pedale del freno. | `-1.0` (Rilasciato) a `1.0` (Premuto) |

---

## 🛠️ Logica di Caricamento e Parsing

Il software gestisce questi dati tramite due funzioni chiave in `utils.py`:

1. **`buttonMap`**: Se il file non esiste, questa funzione cicla gli array `button` e `axis` definiti in `obj.py`, richiedendo l'input all'utente. Se l'input è vuoto, assegna i valori presenti nei `preset` (ottimizzati per hardware standard).
2. **`loadMap`**: Legge il file e converte i valori (salvati come stringhe nel JSON) in numeri interi (`int`), restituendo due dizionari pronti per l'uso da parte di Pygame.

> **⚠️ Attenzione:** Non modificare manualmente il file `config.json` a meno che tu non conosca esattamente gli ID assegnati dal tuo sistema operativo alla periferica. In caso di errore, cancella il file e riavvia il programma per rigenerarlo.

---

## 🚀 Verso la Trasmissione (Data Packet)

Oltre alla configurazione, il software genera pacchetti JSON in tempo reale per l'invio dati. Un tipico pacchetto di controllo ha questa forma:

```json
{
    "volante": 0.45,
    "acceleratore": 1.0,
    "freno": -1.0
}

```

---

**[[Home]]** | **[[Architettura]]**
