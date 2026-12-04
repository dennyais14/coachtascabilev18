# Coach Tascabile V18.1 — Fit Express Milano Isola

## Installazione / aggiornamento

1. Dalla V18, aprire **Volume & dati → Esporta backup JSON**. Conservare il file.
2. Scompattare lo ZIP sul Mac. Caricare il contenuto della cartella `coach_tascabile_v18` nella stessa directory del repository GitHub Pages già utilizzato (non creare una cartella aggiuntiva nel sito). Non pubblicare il backup JSON.
3. Aprire in Safari il proprio URL GitHub Pages con `?v=18.1`. Attendere il caricamento degli asset, verificare la versione e poi l'accesso dalla schermata Home. Per un primo utilizzo: Condividi → Aggiungi alla schermata Home.
4. Se la settimana era già configurata nella V18, rimane invariata. In una settimana senza serie registrate, usare **Imposta settimana Fit Express**. In una settimana iniziata, cambiare luogo solo sulle sedute senza serie; non sommare due programmi. Per settimane nuove il programma Fit Express è il predefinito.
5. In Palestre aprire Fit Express Milano Isola e verificare inventario, incrementi, manubri disponibili. La Seated Dip è una identificazione probabile: abilitarla solo dopo conferma. Lat Machine e Pulley sono segnalati dalla checklist, non documentati in foto.

## Cambiamenti

- 18 dettagli fotografici univoci (20 foto ricevute, duplicati per tipologia esclusi), ritagliati per limitare la presenza di persone e riflessi; galleria e guida in Allenamento, Palestre e Strength Lab. Non sono nuove infografiche complete di esecuzione. Prima di pubblicare su un repository pubblico verifica che le immagini siano condivisibili.
- 15 varianti aggiuntive, incluse Incline Pure Strength, Low Row Pure Strength, Leg Press a pacco pesi, Seated Calf, panca Scott EZ, hip thrust con bilanciere, Smith, abductor/adductor, pullover ai cavi e stair climber.
- Programma separato Fit Express: 93 serie pianificate, 5 sedute. Lower A comprende Leg Extension; per mantenere il volume si riducono Bulgarian e plank. Un solo RDL. Nel Lower A calf in piedi; nel Lower B seated calf. Il programma principale V18 e Forma a V sono invariati come struttura e restano selezionabili. Ogni seduta consente varianti casa/palestra/vacanza.
- Unità distinte: kg per lato (Pure Strength e Smith), kg totali dischi aggiunti (Seated Calf), kg indicati sul pacco pesi, kg totali barra inclusa, kg/manubrio. Il carico intrinseco dei macchinari a dischi e della Smith non è conosciuto: per tali nuove varianti la formula del massimale non viene applicata ai soli dischi, ma si usa la prestazione reale. Increments non presunti: immettere i valori effettivi per la palestra o per macchina.
- RIR non precompilato: registrare il valore effettivo. Strength Lab filtra il risultato per macchina, senza usare il test di un'altra macchina come riferimento.
- Dati V18: chiave `coach_v18_home_gym` e versione schema 18 mantenute; nessuna conversione dei vecchi carichi. Profilo Fit Express aggiunto se assente, senza alterare gli altri profili. Backup V18 compatibile; se già presente una palestra con nome simile, il preset è aggiunto separatamente.
- Versione cache PWA aggiornata. I file precedenti e l'archivio V17 sono conservati.

## Programma Fit Express (default, alternative selezionabili)

| Giorno | Esercizi | Serie |
|---|---|---:|
| Upper A | Chest Press 4, croci cavi 2, Low Row 3, trazioni 3, Delts 3, Scott 2, overhead cavo 2, hanging knee raise 2 | 21 |
| Lower A | Leg Press 3, Bulgarian 2, Leg Extension 2, Prone Leg Curl 3, calf in piedi 3, plank 2 | 15 |
| Upper B | Lat Machine 4, Low Row 3, Shoulder Press 3, Delts 3, Reverse Fly 3, curl cavo 3, pushdown 2 | 21 |
| Lower B | RDL 3, hip thrust bilanciere 3, step-up 3, Prone Leg Curl 2, Seated Calf 3, crunch machine 2, Pallof 2 | 18 |
| Upper C | Incline Chest Press 4, dip 2, chin-up 3, Delts 3, Reverse Fly 2, Scott/cavo 2, overhead 2 | 18 |

Se dip libere non sono controllate, scegliere una variante assistita se disponibile oppure elastico sicuro (da aggiungere all'inventario se presente). La Seated Dip è un'alternativa di spinta, non un test di dip libere. Nessuna conversione tra macchine.

## Verifiche

- Sintassi JavaScript verificata con Node.
- Test UI Chromium 390 px con HTML e script incorporati e storage simulato: profilo palestra, selezione di esercizi/luoghi, unità distinte, registrazione serie, test Strength Lab, galleria e volume settimanale riusciti. Nessun errore JS rilevato durante le prove.
- 102 percorsi precache controllati, tutti presenti; manifest e riferimenti aggiornati. Il server locale è bloccato nell'ambiente di test: service worker, migrazione dello storage reale, installazione iPhone e modalità offline effettiva restano da verificare su Safari/GitHub Pages.
- Carichi di partenza e incrementi, peso barra e modello esatto della Seated Dip non verificati. Non si presume disponibilità di macchinari non documentati o non segnalati.

Schede di riferimento del produttore: https://www.technogym.com/it-IT/product/pure-strength-incline-chest-press_MG15.html ; https://www.technogym.com/it-IT/product/pure-strength-seated-dip_MG55.html ; https://www.technogym.com/it-IT/product/pure-strength-seated-calf_MG46.html . Le specifiche di catalogo non sostituiscono il controllo della macchina in palestra.
