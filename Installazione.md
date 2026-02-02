Ecco una guida completa ed esaustiva per la pagina **Installazione** della wiki, formattata in Markdown e divisa chiaramente per sistema operativo:

---

# 🛠️ Guida all'Installazione

Questa pagina spiega come configurare l'ambiente di sviluppo per il progetto **SquadraCorse**. Assicurati di avere [Python 3.x](https://www.python.org/) installato sul tuo sistema prima di iniziare.

## 1. Clonazione del Progetto

Per prima cosa, scarica il repository sul tuo computer locale:

```bash
git clone https://github.com/tuo-username/squadracorse.git
cd squadracorse

```

---

## 2. Configurazione Ambiente (Windows) 🪟

Segui questi passaggi se utilizzi un sistema Windows (PowerShell o Prompt dei comandi):

### Creazione dell'ambiente virtuale

Crea l'ambiente virtuale rinominandolo obbligatoriamente `.venv`:

```powershell
python -m venv .venv

```

### Attivazione

Attiva l'ambiente per isolare le dipendenze:

```powershell
.\.venv\Scripts\activate

```

### Installazione librerie

Installa i pacchetti necessari tramite il file `requirements.txt`:

```powershell
pip install -r requirements.txt

```

---

## 3. Configurazione Ambiente (Linux) 🐧

Segui questi passaggi su Ubuntu, Debian o altre distribuzioni Linux:

### Creazione dell'ambiente virtuale

Crea l'ambiente virtuale `.venv`:

```bash
python3 -m venv .venv

```

### Attivazione

Attiva l'ambiente:

```bash
source .venv/bin/activate

```

### Installazione librerie

Installa i pacchetti necessari:

```bash
pip install -r requirements.txt

```

---

## 🔍 Verifica dell'Installazione

Per verificare che tutto sia stato configurato correttamente, prova a visualizzare la lista dei pacchetti installati:

```bash
pip list

```

Dovresti vedere librerie come `pygame` o altre specifiche elencate nel file requirements.

## 💡 Note importanti

* **Nome cartella:** L'ambiente virtuale deve chiamarsi esattamente `.venv` perché è già incluso nel file `.gitignore` (per evitare di caricare file pesanti e inutili sul server).
* **Aggiornamento:** Se il file `requirements.txt` viene modificato da altri collaboratori, esegui nuovamente il comando `pip install -r requirements.txt` per aggiornare il tuo ambiente.

---

**[[Home]]**