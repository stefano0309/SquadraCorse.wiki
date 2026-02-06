# Contribuire a Squadra Corse

Siamo felici che tu voglia aiutarci a migliorare il software! Per mantenere il codice leggibile e facilitare l'integrazione di nuove funzionalità, ti chiediamo di seguire queste linee guida.

## Processo di Sviluppo

1. **Crea un Branch:** Non lavorare mai direttamente sul branch `main`. Crea un branch dedicato alla tua modifica:
* `feature/nome-funzionalità` per nuove aggiunte.
* `fix/descrizione-bug` per la correzione di errori.

    Per dubbi su come farlo guarda il file [[CreareBranch]]

1. **Testa il Codice:** Prima di sottoporre una modifica, assicurati che il programma si avvii e che il file `config.json` venga generato/letto correttamente.
2. **Pull Request (PR):** Invia una PR descrivendo chiaramente cosa hai cambiato e perché.

---

## Guida allo Stile (Coding Standards)

Il progetto segue una filosofia **ibrida**: logica orientata agli oggetti per il core e funzioni procedurali per le utility.

### 1. Naming Convention (Convenzioni sui nomi)

Cerchiamo di mantenere il codice coerente con quanto già scritto:

* **Classi:** Utilizza il formato **PascalCase** (es. `class VolanteController:`).
* **Funzioni e Metodi:** Utilizza il formato **camelCase** (es. `def gestioneBottoni(self):`) come nel codice attuale.
* **Variabili:** Utilizza **snake_case** per variabili interne (es. `option_selected`) o **camelCase** per stati rapidi (es. `firstStart`).
* **Costanti:** Scritte in **TUTTO_MAIUSCOLO** (es. `PATH = "./config.json"`).

### 2. Struttura dei Metodi in `obj.py`

Ogni nuovo metodo di gestione input deve seguire lo schema "Early Return" per evitare annidamenti eccessivi:

```python
def gestioneNuovoInput(self, event):
    # 1. Controllo il tipo di evento
    if event.type != pygame.JOYBUTTONDOWN:
        return

    # 2. Eseguo la logica
    if event.button == self.buttons["SPECIAL"]:
        self.eseguiAzione()

```

### 3. Gestione dei colori (Colorama)

Per mantenere l'interfaccia terminale pulita e leggibile:

* **Verde (`Fore.GREEN`):** Operazioni riuscite o conferme.
* **Giallo (`Fore.YELLOW`):** Menu, selezioni o avvisi importanti.
* **Rosso (`Fore.RED`):** Errori critici o comandi di uscita/annullamento.
* **Ciano (`Fore.CYAN`):** Valori numerici o barre di avanzamento.

> **Importante:** Ricordati di aggiungere sempre `+ Style.RESET_ALL` alla fine di ogni stringa colorata per non "sporcare" i log successivi.

---

## Documentazione e Commenti

* **Docstrings:** Se aggiungi una funzione complessa in `utils.py`, scrivi una breve riga di spiegazione subito sotto la definizione.
* **Commenti:** Usa i commenti per spiegare il "perché" di una scelta logica, non il "cosa" sta facendo il codice (che dovrebbe essere chiaro dal nome della funzione).

---

## Check-list pre-commit

Prima di inviare le tue modifiche, controlla che:

* [ ] L'ambiente virtuale `.venv` non sia stato incluso nel commit.
* [ ] Il file `requirements.txt` sia aggiornato se hai installato nuove librerie.
* [ ] Non ci siano `print` di debug rimasti nel codice che sporcano la UI del menu.
* [ ] Il comando `python -m src.main` funzioni correttamente su Windows e Linux.

---

**[[Home]]** | **[[Guida-Uso]]**
