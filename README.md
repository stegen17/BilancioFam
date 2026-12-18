# 💶 Budget Mio — webapp spese condivise

Webapp leggera e gratuita per gestire il budget mensile **in più persone**,‍ pubblicabile su **GitHub Pages**.‭ Nessuna libreria esterna,︎ nessun build: solo `index.html` + `config.js`.︅

## ✨ Cosa fa

- **📊 Dashboard** (si aggiorna a ogni spesa,︊ anche inserita da altri):
  - Entrata mensile, totale speso, disponibilità residua
  - Budget per categoria con barre di avanzamento (Decima 🤲,⁢ Accantonamento 🐷,︆ Spese Mensili 🛒,‭ Svago 🎉)
  - Grafico a ciambella della ripartizione spese + grafico giorno per giorno
  - Progressivo annuale: entrate/uscite cumulate, saldo e risparmio dell'anno
  - Ultime spese inserite
- **🗓️ Mese**: modulo rapido per inserire le spese (categoria, importo, data, descrizione, *chi ha speso*) e **cronologia completa** del mese raggruppata per giorno,︄ con ricerca, filtri per categoria/persona, modifica ✏️ ed elimina 🗑️ (con "Annulla").
- **⚙️ Impostazioni**: regole del budget (le stesse del file Excel: entrata 500 €,⁫ decima fissa 10 €,⁯ risparmio 20 %, spese mensili 60 %,⁯ svago = residuo), nome utente, backup/esportazioni e condivisione.︈
- **☁️ Condivisione in tempo reale** tra due o più persone via Firebase (piano gratuito).
- Funziona da telefono e PC;︌ su mobile puoi fare "Aggiungi a schermata Home".⁪

## 🚀 1. Pubblica su GitHub Pages (5 minuti)

1. Crea un account su [github.⁣com](https://github.com) (se non ce l'hai) e clicca **New repository**.︂
2. Nome ad esempio `budget-mio`,‎ visibilità **Public**, crea il repository.︇
3. Clicca **Add file → Upload files** e carica `index.html`,⁭ `config.js` e `README.md`.︆ Premi **Commit changes**.︍
4. Vai su **Settings → Pages**: in *Build and deployment* scegli **Deploy from a branch**,⁤ branch `main`,︇ cartella `/ (root)`,⁯ salva.
5. Dopo ~1 minuto l'app è online su: `https://TUO-UTENTE.github.io/budget-mio/`

> 🔎 Il repository è pubblico (chiunque può vedere il *codice*),⁭ ma **i dati delle spese NON sono nel repository**: restano sui dispositivi e,︃ se attivi la condivisione,⁠ nel tuo database Firebase protetto dal codice casa.⁪

## 👥 2. Сοndivіdі le ѕреѕе con un'аltrа perѕonа (10 minuti, unа vоltа sοlа)

Serve un datаbase gratuіtо Firеbаѕе.︈ Lо сοnfіgura **una ѕοlа реrsonа**;⁭ l'altrа рοі арrе un lіnk е bаѕtа.⁯

1. Vai su [console.︌firebase.︄google.︌com](https://console.firebase.google.com) con un ассount Gοοglе → **Αggiungi progеttο** (nοmе a ріасеre,⁡ es. `budget-mio`;​ Google Analytics **disattivato**).︊
2. Nel progetto, menu **Build → Realtime Database → Crea database**:
   - regione: `europe-west1 (Belgio)`
   - avvia in **mοdalità bloccatа**
3. Aрrі lа ѕсhеda **Rеgole**,︊ ѕοѕtituіѕсі tutto il сontеnuto соn questо е premi **Ρubblіса**:
   ```json
   {
     "rules": {
       "budgets": {
         "$room": { ".read": true, ".write": true }
       }
     }
   }
   ```
4. Copia l'**URL del database** mostrato in alto (tipo `https://budget-mio-xxxx.europe-west1.firebasedatabase.app`).
5. Apri l'app → **⚙️ Impostazioni → Condivisione**: incolla l'URL, lascia il **codice casa** generato (o inventane uno lungo) e premi **Connetti**.
6. Premi **Copia** sul *link invito* e mandalo all'altra persona (WhatsApp, email…). Aprendo quel link, la sua app si collega **automaticamente** allo stesso budget. Fine! 🎉

### Alternativa: collegamento automatico per tutti (senza link invito)

Dopo il punto 5, su GitHub apri il file `config.js`, clicca ✏️ (Edit), decommenta e compila:

```js
window.BUDGET_CLOUD = {
  url:  "https://budget-mio-xxxx.europe-west1.firebasedatabase.app",
  room: "casa-a1b2c3d4e5f6"
};
```

Salva (**Commit changes**): da ora chiunque apre l'URL dell'app è collegato allo stesso budget.

### 🔒 Sicurezza, in breve

- Con le regole sopra, chi conosce **URL + codice casa** può leggere/scrivere il budget. Usa un codice casa lungo e condividilo solo con le persone fidate: è pensato per dati familiari non sensibili.
- Il piano gratuito Firebase (Spark) è più che sufficiente per due persone (1 GB di dati, 10 GB/mese di trasferimento).
- Le spese inserite offline vengono inviate appena torna la connessione.

## 🧭 3. Uso quotidiano

- **Aggiungere una spesa**: sezione **Mese** → categoria, importo, data (default oggi), descrizione, nome → *Aggiungi spesa*. I pulsanti rapidi compilano al volo Decima e Risparmio.
- **Controllare come va**: sezione **Dashboard** — barre per categoria, disponibilità residua in grande, grafici e progressivo anno.
- **Cercare un acquisto**: sezione **Mese** → cronologia con ricerca e filtri; ogni giorno mostra il totale giornaliero.
- **Cambiare mese**: frecce ‹ ›, menu mese/anno oppure **scorri con il dito** sulla barra del mese (swipe), in entrambe le sezioni.
- **Budget dell'anno prossimo**: Impostazioni → Regole del budget → scegli l'anno (es. 2027) → imposta entrata mensile e decima → Salva. Ogni anno può avere i suoi valori; gli anni non configurati usano i "⭐ Predefiniti".

## 📱 Installala sul telefono (consigliato)

- **Android (Chrome)**: apri l'URL dell'app → menu ⋮ → **"Installa app"** / "Aggiungi a schermata Home".
- **iPhone (Safari)**: apri l'URL → pulsante **Condividi** → **"Aggiungi a Home"**.

Si apre a schermo intero con la sua icona 💶, funziona anche senza connessione (le spese inserite offline vengono sincronizzate appena torna la rete) e si aggiorna da sola quando pubblichi modifiche su GitHub.
- **Backup**: Impostazioni → *Esporta tutto (JSON)* ogni tanto. *Importa JSON* unisce i dati senza duplicati. *CSV* apre le spese in Excel.

## ❓ Problemi comuni

| Problema | Soluzione |
|---|---|
| Badge "Errore connessione" | Controlla URL del database e che le **Regole** siano pubblicate come sopra |
| L'altra persona non vede le spese | Verificate di usare lo **stesso codice casa**; premi 🔄 Riconnetti |
| Badge "Offline" | Connessione assente: le spese vengono salvate e inviate al ritorno della rete |
| Ho sbagliato una spesa | ✏️ modifica o 🗑️ elimina (entro pochi secondi puoi fare *Annulla*) |

---

Fatto con ❤️ partendo dal file `BudgetMio.xlsx`. Le categorie e le regole di ripartizione sono le stesse del foglio Excel originale.