COACH TASCABILE V18.2 — TRAINING LOG EDITION
Novità e istruzioni aggiornate: AGGIORNAMENTO_V18_2.md.
Le note V18.1 e V18 sono mantenute sotto come riferimento storico.

COACH TASCABILE V18.1 — FIT EXPRESS EDITION
=============================================
Versione candidata all'installazione (PWA statica, nessun backend).
Base effettivamente disponibile: coach_tascabile_v17_3.zip (non V17.4).
La V17.3 contiene già il curl di Upper A 2×10–15, 60s e le estensioni
sopra la testa. Il file grafico aggiuntivo specifico della V17.4 non era
reperibile; è mantenuta l'illustrazione della V17.3. Nessun asset originale
rimosso. I 77 file nella cartella assets sono conservati.

INSTALLAZIONE / AGGIORNAMENTO SU GITHUB PAGES
1. Esporta eventuali backup o conserva screenshot dei dati precedenti.
   Conserva una copia del repository precedente e dello ZIP.
2. Estrai la cartella coach_tascabile_v18. Carica i FILE INTERNI, compresa
   assets/, nella directory già pubblicata con GitHub Pages. Non creare
   una cartella annidata nella root se non intendi cambiare l'URL.
3. Mantieni lo stesso dominio/origine del sito precedente per conservare
   localStorage. Evita di cancellare i dati Safari o disinstallare la PWA.
4. Apri il sito aggiornato in Safari con ?v=18.1, attendi il caricamento
   iniziale completo e la cache (circa 80 MB di infografiche preesistenti).
   Se vedi ancora la versione precedente, ricarica una volta il sito.
5. Su iPhone: Condividi > Aggiungi alla schermata Home; se già presente,
   apri l'icona precedente e controlla che mostri V18.1. Su versioni iOS
   diverse la voce di menu può variare.
6. Verifica prima di allenarti che dati, timer, voce, immagini e schermate
   funzionino; chiudi e riapri la PWA in modalità aereo dopo il primo
   caricamento. Il supporto di suono/voce/Wake Lock dipende da Safari,
   sistema operativo, autorizzazioni e disponibilità del dispositivo.

PRIMO UTILIZZO
• Coach V18 > Palestre: Home Gym e Vacation preimpostati. Aggiungi una
  palestra professionale e spunta solo i macchinari presenti; indica
  incrementi, manubri disponibili e limiti. Per ciascuna macchina usa
  sempre lo stesso identificativo e unità, per es. Chest press A.
• Allenamento: scegli settimana, programma e fase. Per la singola seduta
  scegli giorno e luogo; se un esercizio non è disponibile, l'app mostra
  slot non eseguito. Non aggiungere la scheda V17 alle sedute V18.
• Scegli variante e unità prima di registrare serie. I dati della variante
  sono separati per luogo, unità e identificativo macchina. Non esiste
  conversione automatica tra bilanciere, manubri o macchina.
• Registra ripetizioni, carico, RIR, tecnica, fastidio. Salvataggio serie
  con recupero automatico e pulsante pausa/salta. Concludi la seduta per
  renderla eleggibile alla raccomandazione di doppia progressione.
• Strength Lab: seleziona combinazione, segui protocollo, registra test
  submassimale e condizioni. Un solo test prioritario nella seduta di
  calibrazione. Registra la stessa serie nella seduta, non aggiungere una
  serie extra. L'eventuale e1RM è teorico e non è un invito a provarlo.
• Il carico manuale ha priorità finché non viene rimosso; le prestazioni
  reali di sedute normali concluse hanno priorità sui test. Raggiunto il
  limite alto in tutte le serie allo stesso carico, con tecnica buona,
  senza dolore e RIR ≥2, l'app suggerisce un incremento disponibile.
  Per l'assistenza, il verso della progressione è invertito. Per corpo
  libero/elastici/isometrie si privilegia qualità e ripetizioni/durata.
• Volume & dati: riepilogo dirette/indirette, diario, backup JSON inclusivo
  delle chiavi storiche. Importazione sostituisce i dati V18: esporta
  sempre prima. Non cancellare l'archivio V17 se vuoi preservarlo.
• Profilo: tutti i valori di partenza e obiettivo sono modificabili.
  BF e massa magra sono stime; la data del girovita è approssimativa.

ARCHITETTURA
index.html, styles.css, app.js: UI originale + nuova scheda V18.
v18-data.js: inventario, varianti, slot, programmi e metadati.
v18.js: planner settimanale, registri, Strength Lab, profilo, backup.
manifest.json, service-worker.js: manifest V18 e cache di tutti gli asset.
assets/: 77 file storici invariati. Nuovi macchinari: schede testuali,
non nuove infografiche specifiche. Alcuni esercizi mostrano illustrazioni
storiche di riferimento, non l'esatto modello del macchinario.

LIMITI / VERIFICHE
Test effettuato in Chromium con DOM mobile 390×844, JS e CSS iniettati
localmente e localStorage simulato: avvio, salvataggio serie, timer UI,
creazione palestra, test Epley/Brzycki, profilo, riepilogo volume.
Controllo sintattico JS, integrità dello ZIP e risorse cache. Non è stato
possibile eseguire un server HTTP navigabile in questo ambiente
(ERR_BLOCKED_BY_ADMINISTRATOR), né verificare service worker e offline
su Safari/iPhone, installazione sul dispositivo, voce o Wake Lock reali.
Non pubblicato automaticamente su GitHub. I dati V17 sono lasciati nel
formato originale e consultabili nell'archivio, non convertiti in serie
V18 perché non contengono tutti i campi e i contesti necessari.
Le preferenze di giorni/minuti non generano ancora un piano automatico
personalizzato al di fuori dei programmi da 5 o 4+1 giorni.
Non è un dispositivo medico: dolore persistente o limitazione di ROM
richiedono valutazione di un professionista qualificato.

V18.1: leggere prima AGGIORNAMENTO_V18_1.md per installazione, inventario e limitazioni.
