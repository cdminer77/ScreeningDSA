# Screening DSA — Valutazione delle Difficoltà di Apprendimento

**Screening DSA** è un'applicazione web interattiva, moderna e ad alte prestazioni progettata per lo screening orientativo precoce dei Disturbi Specifici dell'Apprendimento (DSA) nei bambini, ragazzi e adulti. 

Esplora **25 indicatori** distribuiti in **7 aree cognitive** fondamentali per individuare segnali riconducibili a dislessia, disortografia, disgrafia e discalculia, basandosi sui criteri della **Consensus Conference 2011** e i principi della **Legge 170/2010** italiana.

> [!WARNING]
> **Avviso Clinico Importante:** Questo strumento ha scopo puramente **orientativo e di screening precoce**. Non costituisce, né sostituisce in alcun modo, una diagnosi medica o specialistica. Qualsiasi profilo di rischio emerso deve essere validato da specialisti clinici abilitati (neuropsichiatri infantili, psicologi, logopedisti) del Servizio Sanitario Nazionale (ASL/NPI) o privati accreditati.

---

## ✨ Funzionalità Chiave

- **Design System Premium**: Interfaccia utente pulita, elegante e accogliente con palette di colori personalizzata in toni petrolio/teal, progettata per infondere serenità e professionalità.
- **Dark Mode Nativa**: Supporto completo per il tema scuro con switch manuale e transizioni fluide.
- **Salvataggio del Progresso (`localStorage`)**: Salvataggio automatico dello stato del questionario ad ogni risposta. Se la pagina viene ricaricata accidentalmente, l'utente può riprendere esattamente da dove aveva interrotto.
- **Dashboard Risultati Avanzata**: Visualizzazione dettagliata del punteggio complessivo e delle singole aree cognitive tramite grafici ad anello SVG animati e fasce di rischio cromatiche.
- **Referto PDF Ottimizzato (A4 Stampa)**: Fogli di stile CSS dedicati alla stampa (`@media print`) per generare un referto cartaceo o PDF formale, pulito, privo di elementi web (come pulsanti o selettori di tema) e impaginato come un documento clinico ufficiale.
- **Accessibilità WCAG 2.1**: Supporto completo per la navigazione tramite tastiera, gestione del focus, contrasti cromatici ad alta leggibilità e conformità per i lettori di schermo (ARIA roles).
- **Zero Dipendenze**: Sviluppato in puro HTML5, CSS3 moderno e Vanilla JavaScript. Velocissimo nel caricamento e completamente autonomo.

---

## 🛠️ Come Utilizzarlo Localmente

L'applicazione è interamente client-side, non richiede database o server di backend:

1. **Doppio Click**: È sufficiente fare doppio click sul file `index.html` per aprirlo in qualsiasi browser moderno.
2. **Server Locale**: Se si desidera eseguirlo tramite un server di sviluppo locale, è possibile utilizzare estensioni come *Live Server* in VS Code, oppure digitare nel terminale:
   ```bash
   npx serve .
   ```

---

## 🚀 Guida alla Pubblicazione su GitHub Pages

L'applicazione è strutturata con il file principale nominato `index.html`, rendendo la pubblicazione su **GitHub Pages** immediata e gratuita. Segui questi passi:

### 1. Invia le modifiche al tuo repository GitHub
Apri il terminale all'interno della cartella del progetto ed esegui i seguenti comandi:
```bash
git add .
git commit -m "style: major redesign and publication setup"
git push origin main
```
*(Nota: se il tuo branch principale si chiama `master`, sostituisci `main` con `master`)*.

### 2. Attiva GitHub Pages
1. Vai sulla pagina del tuo repository su **GitHub** (es. `https://github.com/cdminer77/ScreeningDSA`).
2. Fai click sulla scheda **Settings** (Impostazioni) in alto a destra.
3. Nella barra laterale sinistra, sotto la sezione *Code and automation*, fai click su **Pages**.
4. Sotto **Build and deployment**:
   - Alla voce *Source*, seleziona **Deploy from a branch**.
   - Sotto *Branch*, seleziona **main** (o `master`) e lascia la cartella su **`/ (root)`**.
5. Fai click sul pulsante **Save** (Salva).

### 3. Fatto! 🎉
Entro 1-2 minuti, GitHub compilerà il sito. Troverai il link del tuo sito web pubblicato in cima alla stessa pagina delle impostazioni di GitHub Pages (avrà una struttura simile a: `https://cdminer77.github.io/ScreeningDSA/`).

---

## 📚 Struttura delle Aree Cognitive Rilevate

1. **📖 Lettura (Dislessia)**: Confusione di lettere, omissione di parole, velocità e comprensione del testo.
2. **✏️ Scrittura e Ortografia (Disortografia/Disgrafia)**: Errori fonologici, disordine nella grafia, lentezza esecutiva.
3. **🧠 Memoria e Apprendimento**: Memorizzazione di sequenze ordinate, comprensione di istruzioni complesse, orientamento destra/sinistra.
4. **🗣️ Linguaggio Orale**: Ritardi pregressi nel linguaggio, recupero lessicale (fenomeno "sulla punta della lingua").
5. **🔢 Matematica e Calcolo (Discalculia)**: Calcolo a mente, confusione di simboli, gestione del tempo e lettura dell'orologio.
6. **🎯 Attenzione e Organizzazione**: Mantenimento del focus, smarrimento di oggetti, pianificazione autonoma.
7. **💭 Sfera Emotiva e Comportamentale**: Livello di frustrazione, ansia da prestazione e discontinuità nel rendimento.
