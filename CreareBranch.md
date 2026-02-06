### Creare un Branch e una Pull Request con Git

Questa guida spiega passo passo come creare un branch, lavorare su una modifica e aprire una pull request su GitHub.

---

## 1. Cos’è un Branch

Un **branch** è una copia del codice principale (di solito `main` o `master`) su cui puoi lavorare senza modificare direttamente il progetto principale.
Serve per sviluppare nuove funzionalità o correggere bug in modo sicuro.

---

## 2. Creare un Nuovo Branch

Per prima cosa, assicurati di essere nel branch principale e di avere il codice aggiornato:

```bash
git checkout main
git pull origin main
```
Ora crea un nuovo branch e spostati su di esso:

```bash
git checkout -b nome-branch
```

## 3. Lavorare sul Branch
A questo punto puoi modificare i file del progetto.
Quando hai finito, controlla le modifiche:
```bash
git status
```
Aggiungi i file modificati:
```bash
git add .
```
E crea un commit:
```bash
git commit -m "Descrizione chiara della modifica"
```
## 4. Inviare il Branch su GitHub

Per caricare il branch remoto:
```
git push origin nome-branch
```

Esempio:
```bash
git push origin feature-login
```
## 5. Cos’è una Pull Request

Una pull request (PR) è una richiesta per unire il tuo branch al branch principale del progetto.
Serve per far revisionare il codice prima di integrarlo.

## 6. Creare una Pull Request su GitHub

1. Vai sul repository su GitHub

2. Comparirà un messaggio che ti propone di creare una pull request

3. Clicca su "Compare & pull request"

4. Inserisci:

- Titolo chiaro

- Descrizione della modifica

5. Clicca su "Create pull request"

## 7. Dopo la Pull Request

Il codice può essere revisionato e possono essere richieste modifiche. Una volta approvata, la PR (Pull Request) viene mergeata nel branch principale

## 8. Pulizia Finale (opzionale)

Dopo il merge puoi eliminare il branch:
```bash
git branch -d nome-branch
git push origin --delete nome-branch
```
