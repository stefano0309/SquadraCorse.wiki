Ciao! Questa è un'ottima base di partenza. Per rendere la wiki di **SquadraCorse** davvero professionale e "user-friendly" per i nuovi collaboratori, dobbiamo lavorare sulla chiarezza visiva e sulla struttura delle informazioni.

Ecco una versione migliorata della home page, con un tono più tecnico ma accessibile, una formattazione pulita e una sezione dedicata all'architettura di sistema.

---

# 🏎️ SquadraCorse Wiki

Benvenuti nel repository ufficiale del progetto **SquadraCorse**. Questa applicazione console funge da ponte (bridge) tra l'input dell'utente e l'hardware della macchinina, garantendo un controllo fluido e reattivo.

## 📌 Panoramica del Progetto

L'obiettivo principale è interfacciare periferiche di gioco (Volanti, Joystick, Gamepad) con un'architettura remota montata su un veicolo RC. Il software campiona i dati degli assi e dei pulsanti e li trasmette in tempo reale al sistema di controllo del veicolo.

---

## 📂 Struttura del Codice

Il progetto è modulare per facilitare la manutenzione. Il cuore della logica è suddiviso in tre componenti principali:

| File | Responsabilità |
| --- | --- |
| `main.py` | Punto di ingresso dell'applicazione e gestione del loop principale. |
| `obj.py` | Gestione dell'interfaccia con le periferiche (HID) e normalizzazione degli input. |
| `utils.py` | Funzioni principali del programma. |

---

## 🚀 Guida Rapida all'Esecuzione

Prima di procedere, assicurati di aver completato i passaggi descritti nella pagina di [[Installazione]] (configurazione ambiente virtuale e dipendenze).

### Avvio dell'applicazione

1. **Attiva l'ambiente virtuale** (`venv`).
2. **Esegui il comando** dedicato al tuo sistema operativo:

* **Windows:**
```bash
python -m src.main

```


* **Linux/macOS:**
```bash
python3 -m src.main

```



---

## 🛠️ Contribuire al Progetto

Se desideri aggiungere nuove funzionalità o supportare nuovi controller:

1. Consulta la sezione [[Architettura]] per capire come vengono mappati i dati.
2. Leggi [[Contribuire]] per mantenere lo stile del codice uniforme.
3. Apri una *Pull Request* descrivendo le modifiche effettuate.

> **Nota:** Assicurati che il controller sia collegato e riconosciuto dal sistema operativo prima di avviare lo script.

