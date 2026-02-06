# Squadra Corse Wiki

Benvenuti nella wiki ufficiale del progetto **Squadra Corse Vallauri**. Questa applicazione console funge da ponte (bridge) tra l'input dell'utente e l'hardware della macchinina, garantendo un controllo fluido e reattivo.

![Logo IIS Vallauri ](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR5ArEsCuGnQMDTdWn5Vb-JK_nA8KyLcBEyjA&s)


## Panoramica del Progetto

L'obiettivo principale è interfacciare periferiche di gioco (Volanti, Joystick, Gamepad) con un'architettura remota montata su un veicolo RC. Il software campiona i dati degli assi e dei pulsanti e li trasmette in tempo reale al sistema di controllo del veicolo.

---

## Struttura del Codice

Il progetto è modulare per facilitare la manutenzione. Il cuore della logica è suddiviso in tre componenti principali:

| File                       | Responsabilità                                                                    |
| -------------------------- | --------------------------------------------------------------------------------- |
| `Transmitter/src/main.py`  | Punto di ingresso dell'applicazione e gestione del loop principale.               |
| `Transmitter/src/obj.py`   | Gestione dell'interfaccia con le periferiche (HID) e normalizzazione degli input. |
| `Transmitter/src/utils.py` | Funzioni principali del programma.                                                |
| `Receiver/LoRaRx.ino`      | Receiver dei dati dal computer principale                                         |
| `Receiver/LoRaTx.ino`      | Manda i dati della macchina alla telemetria                                       |
---

## Guida Rapida all'Esecuzione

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

## Contribuire al Progetto

Se desideri aggiungere nuove funzionalità o supportare nuovi controller:

1. Consulta la sezione [[Architettura]] per capire come vengono mappati i dati.
2. Leggi [[Contribuire]] per mantenere lo stile del codice uniforme.
3. Apri una *Pull Request* descrivendo le modifiche effettuate.

> **Nota:** Assicurati che il controller sia collegato e riconosciuto dal sistema operativo prima di avviare lo script.

