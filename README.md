# Le mie pastiglie — app collegata a Supabase

## Prima di pubblicare
1. Apri `config.js` e sostituisci `INSERISCI-QUI-EMAIL-ACCOUNT` con l'indirizzo email dell'utente Supabase che hai creato. Non aggiungere la password.
2. Carica tutti i file di questa cartella nella root del repository GitHub Pages.
3. Attendi la pubblicazione e apri il sito. La consultazione è pubblica; per modificare usa la password dell'account condiviso.

## Funzioni presenti
- lettura del programma condiviso dal database Supabase;
- accesso con password (email tecnica configurata nel file, non mostrata all'utente);
- inserimento, modifica ed eliminazione delle voci;
- orari multipli, frequenza giornaliera, ogni 2 giorni, settimanale, giorni selezionati o fino a 20 date;
- navigazione del calendario e conferma/annullamento delle registrazioni.

## Limiti da completare
- Le notifiche push non sono ancora implementate.
- Il manifest contiene un'icona vuota: aggiungere icone PWA prima della distribuzione definitiva.
- Il prototipo usa il fuso orario locale del dispositivo per la navigazione; il servizio notifiche dovrà essere configurato separatamente con Europe/Rome.
- Le policy iniziali rendono i dati leggibili pubblicamente. Non inserire dati personali o sanitari identificabili.
- Le notifiche non sono un allarme medico e possono arrivare in ritardo o non arrivare.
