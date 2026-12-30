# Le mie pastiglie — attivazione notifiche (fase 1)

Questa versione aggiunge il pulsante di attivazione delle notifiche e registra in Supabase la subscription di ogni dispositivo. L'invio automatico non è ancora attivo: sarà configurato nella fase successiva con una Supabase Edge Function e un'attività pianificata.

## 1. Configura config.js

Mantieni `supabaseUrl`, `supabasePublishableKey` e `sharedAuthEmail` già configurati. La chiave VAPID pubblica verrà inserita nel campo `vapidPublicKey` dopo averla generata. Non mettere mai nel file la chiave VAPID privata, la service_role key o password.

## 2. Crea la tabella delle iscrizioni

In Supabase → SQL Editor → New query, esegui tutto il contenuto di `supabase/migrations/20261230_push_subscriptions.sql`.

## 3. Pubblica i file

Carica tutti i file del pacchetto nella root del repository GitHub Pages, sostituendo quelli precedenti. Il service worker ha una nuova versione della cache.

## 4. Attiva il dispositivo

Apri il sito pubblicato, accedi con la password condivisa e premi “Attiva notifiche”. Consenti le notifiche quando il browser lo chiede.

Su iPhone/iPad: apri il sito in Safari, usa Condividi → Aggiungi alla schermata Home, avvia l'app dalla schermata Home e poi attiva le notifiche. Web Push richiede iOS/iPadOS 16.4 o successivo.

## Importante

- Questa fase registra le iscrizioni; da sola non invia ancora notifiche.
- Ogni dispositivo deve attivare separatamente le notifiche.
- Il pulsante richiede il login con l'account condiviso.
- I permessi possono essere negati o revocati dalle impostazioni del browser/dispositivo.
- Le notifiche push possono essere ritardate o non recapitate e non sono un sistema di allarme medico.
- Il database `medications` e `intakes` resta pubblicamente leggibile come già configurato; non inserire dati personali o sanitari identificabili.
