# 🎮 Guida all'Uso del Software

Questa guida ti accompagnerà passo dopo passo dall'accensione del sistema al controllo completo del veicolo.

## 1. Preparazione Hardware

Prima di avviare il software, assicura che:

1. Il **Volante** o il **Joystick** sia collegato tramite USB al computer.
2. I driver della periferica siano correttamente installati (il sistema deve vederlo come un controller di gioco).
3. *(Opzionale)* Se utilizzi un volante con cambio separato o pedaliere multi-asse, assicurati che siano collegate alla base principale.

---

## 2. Primo Avvio e Configurazione

Se è la prima volta che esegui il software, dovrai mappare i tasti.

1. Apri il terminale nell'ambiente virtuale `.venv`.
2. Esegui il comando: `python -m src.main`.
3. **Configurazione Iniziale:** Il terminale ti chiederà di premere i tasti corrispondenti alle funzioni (es. *START*, *EXIT*, *ACCELERATOR*).
* *Consiglio:* Se non inserisci nulla e premi **Invio**, verranno usati i preset standard per volanti Logitech/Thrustmaster.


4. Al termine, verrà creato il file `config.json` e il software caricherà l'interfaccia.

---

## 3. Comandi Rapidi (Mappatura Standard)

Una volta avviato, il software risponde ai seguenti input (basati sul preset standard):

| Tasto Controller | Azione |
| --- | --- |
| **Pulsante PS / Home** | Start/Stop veicolo (Abilita/Disabilita l'invio dati) |
| **Quadrato** | Entra nel menu Impostazioni |
| **X** | Esci dal programma / Torna indietro |
| **Triangolo / L1** | Inserisci Retromarcia |
| **Cerchio / R1** | Disinserisci Retromarcia |

---

## 4. Modalità Impostazioni (Settings)

Puoi calibrare il comportamento del veicolo senza modificare il codice:

1. Premi il tasto **SETTINGS** (Quadrato).
2. Usa le frecce **SU/GIÙ** (D-Pad) per navigare tra:
* **Regolazione massima velocità:** Limita la potenza massima dei motori.
* **Regolazione angolo massimo sterzo:** Definisce quanto le ruote possono girare.
* **Reset mappatura:** Cancella `config.json` per rifare la configurazione da zero.


3. Per modificare un valore:
* Seleziona la voce e premi **SELECT** (Cerchio).
* **Ruota il Volante** a destra per aumentare il valore o a sinistra per diminuirlo.
* Premi di nuovo **SELECT** per confermare.



---

## 5. Guida del Veicolo

Una volta configurato tutto:

1. Premi **START** (Pulsante PS). Vedrai apparire il messaggio `"Avvio del veicolo..."`.
2. **Monitoraggio in tempo reale:** Inizierai a vedere sul terminale i valori correnti:
* `VOLANTE`: da -1.00 (tutto a sx) a 1.00 (tutto a dx).
* `ACCELERATORE`: da -1.00 a 1.00 (in base alla pressione del pedale).
* `FRENO`: da -1.00 a 1.00.


3. **Sicurezza:** Se devi fermarti immediatamente, premi di nuovo **START** per disattivare l'invio dei dati o premi **ESC** sulla tastiera per chiudere tutto.

---

## 💡 Risoluzione Problemi

* **"Nessun controller trovato":** Controlla il cavo USB e assicurati di aver acceso il volante se ha un interruttore dedicato.
* **Valori invertiti:** Se accelerando il valore diminuisce invece di aumentare, elimina `config.json` e rifai la configurazione invertendo la pressione dei pedali quando richiesto.

---

**[[Home]]** | **[[Architettura]]**
