# Le mie pastiglie

Piccola PWA statica in italiano, pensata per GitHub Pages.

## Pubblicazione su GitHub Pages
1. Crea un repository GitHub e carica `index.html`, `manifest.webmanifest`, `service-worker.js` e `icon.svg` nella cartella principale.
2. Apri **Settings → Pages**.
3. In **Build and deployment**, seleziona **Deploy from a branch**, scegli `main` e `/ (root)`, quindi salva.
4. Attendi la pubblicazione e apri l'indirizzo HTTPS generato da GitHub Pages.

## Installazione
- Android/Chrome: menu del browser → **Installa app** o **Aggiungi a schermata Home**.
- iPhone/iPad: Safari → Condividi → **Aggiungi alla schermata Home**.

## Dati e limiti
I dati sono memorizzati nel `localStorage` del browser e non vengono inviati a un server. Cancellando i dati del browser si possono perdere. Non c'è sincronizzazione tra dispositivi.
La PWA può essere aperta offline dopo il primo caricamento. Non implementa notifiche push o promemoria affidabili quando il browser è chiuso. Non usarla come unico sistema per ricordare terapie o assunzioni.
