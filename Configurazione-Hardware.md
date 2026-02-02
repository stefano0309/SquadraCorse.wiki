# 🛠️ Configurazione Hardware e Ambiente da Zero

Questa guida ti permetterà di configurare il sistema operativo e l'hardware per far girare **SquadraCorse**, indipendentemente dalla tua piattaforma.

## 1. Requisiti Hardware

* **Controller:** Volante (Logitech, Thrustmaster, ecc.) o Gamepad (Xbox/PS4-5).
* **PC/SBC:** Un computer con Windows, un PC Linux Desktop o una Raspberry Pi (Linux Server).
* **Cavo:** Connessione USB diretta (evitare hub non alimentati per ridurre la latenza).

---

## 2. Installazione Ambiente Python

### 🪟 Windows (Desktop)

1. **Scarica Python:** Vai su [python.org](https://www.python.org/downloads/) e scarica l'ultima versione (3.10+).
2. **Installazione:** Avvia l'installer. **IMPORTANTE:** Spunta la casella **"Add Python to PATH"** prima di cliccare "Install Now".
3. **Verifica:** Apri il CMD o PowerShell e scrivi:
```bash
python --version

```



### 🐧 Linux (Desktop - Ubuntu/Debian/Mint)

1. **Aggiorna i repository:**
```bash
sudo apt update && sudo apt upgrade -y

```


2. **Installa Python e driver HID:**
```bash
sudo apt install python3 python3-venv python3-pip libsdl2-dev -y

```


*Nota: `libsdl2-dev` è fondamentale per permettere a Pygame di leggere i joystick su Linux.*

### ☁️ Linux Server (Raspberry Pi OS Lite / Ubuntu Server)

Se usi una versione senza interfaccia grafica (CLI), avrai bisogno di librerie aggiuntive per gestire l'input senza un server X attivo:

1. **Installa le dipendenze core:**
```bash
sudo apt install python3 python3-venv python3-pip libsdl2-2.0-0 -y

```


2. **Permessi Utente:** Per leggere il controller senza `sudo`, aggiungi il tuo utente al gruppo `input`:
```bash
sudo usermod -aG input $USER

```


*Riavvia la sessione (disconnetti e riconnetti) per applicare i cambiamenti.*

---

## 3. Configurazione del Controller (Hardware)

### Riconoscimento Periferica

1. **Windows:** Una volta connesso, Windows dovrebbe emettere un suono. Puoi verificare in "Gestione Dispositivi" -> "Human Interface Devices (HID)".
2. **Linux (Desktop & Server):** Verifica che il sistema veda il dispositivo con il comando:
```bash
ls /dev/input/js*

```


Se ricevi un risultato come `/dev/input/js0`, il controller è pronto.

---

## 4. Setup del Progetto (Passaggi Comuni)

Una volta installato Python, segui questi passaggi universali:

1. **Scarica il codice:** (Usa Git o scarica lo ZIP).
2. **Crea l'ambiente virtuale:**
```bash
python -m venv .venv

```


3. **Attiva l'ambiente:**
* **Windows:** `.\.venv\Scripts\activate`
* **Linux:** `source .venv/bin/activate`


4. **Installa le librerie Python:**
```bash
pip install --upgrade pip
pip install -r requirements.txt

```



---

## 🚀 Check-list Finale di Controllo

| Componente | Stato Atteso |
| --- | --- |
| **Python** | Versione 3.10 o superiore |
| **Ambiente** | Cartella `.venv` presente e attiva |
| **Controller** | Connesso via USB e visibile dal sistema |
| **Pygame** | Installato tramite `requirements.txt` |

### 🛑 Errore Comune su Linux Server

Se ricevi l'errore `pygame.error: No available video device`, non preoccuparti. Il nostro software è console-based, ma Pygame a volte cerca un monitor. Assicurati che nel codice `obj.py` l'inizializzazione sia fatta correttamente per l'uso senza display (il codice attuale è già ottimizzato per la console).

---

**[[Home]]** | **[[Guida-Uso]]**
