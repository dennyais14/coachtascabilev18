# Coach Tascabile: audit della base recuperata e revisione del piano

Base V17.3: 6 file di progetto e 77 file in assets (incluse icone). Il file
V17.4 non era reperibile. L'archivio V17.3 contiene già `curl-cavo-manubri-uppera`
(2×10–15, 60s), tre richiami overhead (2 serie per seduta Upper), due richiami
pushdown, hammer curl, ring row, ring push-up e support hold opzionale agli
anelli. Non contiene il PNG dedicato al curl menzionato per V17.4; l'ID usa
`assets/curl_barra_corta.png`. Non è stata inventata una progressione storica
per le dip negative: V17.3 prevede dip assistite/controllate; la V18 offre
anche dip libere 3–5 rip, assistite 6–10 e negative 1×1–2, solo con controllo.

## Chiavi locali originali (non rinominate)

- coach_v11_sets: oggetto con chiave giorno:esercizio e indici serie completate.
- coach_v11_measures: array di misure peso/vita.
- coach_v11_history: array di allenamenti (data, giorno, note).
- coach_v11_loads: carico testuale per ID esercizio, non per macchinario.
- coach_v17_selected_day: indice giorno.
- coach_v17_timer_sound, coach_v17_timer_volume, coach_v17_countdown_voice.
- coach_v18_home_gym: nuovo archivio JSON V18 indipendente.

Lo storico V17 non permette di dedurre carichi numerici, RIR, macchinari e
contesti mancanti in maniera affidabile. Si conserva integralmente nella UI
originaria, senza riutilizzarlo automaticamente nel calcolo V18.

## Ricalcolo del volume settimanale

Convenzione: una serie unilaterale vale una serie per il muscolo interessato
su ciascun lato (non due serie). Ogni slot è contato una sola volta nel totale
seduta. Un muscolo bersaglio principale = diretto; sinergisti = indiretto.
Nessun coefficiente arbitrario per convertire indirette in serie dirette.
Glutei sono anche motori primari di molti esercizi: nella tabella sono
classificati secondari per squat, affondi, step-up e RDL per evitare un doppio
conteggio del totale; ciò non implica che ricevano poco stimolo. I dip sono
conteggiati come petto primario, tricipiti secondari. I face pull sono
classificati deltoidi posteriori; possono anche coinvolgere parte alta del dorso.

| Muscolo | V17.3 dirette | V17.3 indirette | V18 dirette | V18 indirette |
|---|---:|---:|---:|---:|
| Petto | 17 | 0 | 12 | 0 |
| Dorso | 20 | 0 | 16 | 0 |
| Deltoidi laterali | 9 | 3 | 9 | 3 |
| Deltoidi posteriori | 5 | 10 | 5 | 6 |
| Deltoidi anteriori | 3 | 15 | 3 | 10 |
| Bicipiti e brachiale | 12 | 20 | 7 | 16 |
| Tricipiti | 12 | 18 (+2 hold opzionali) | 6 | 13 |
| Quadricipiti | 14 | 0 | 9 | 0 |
| Femorali | 11 | 0 | 8 | 0 |
| Glutei (convenzione sopra) | 4 | 22 | 3 | 12 |
| Polpacci | 8 | 0 | 6 | 0 |
| Core | 12 | non quantificato | 9 | non quantificato |
| Lombari | 0 | 8 RDL (+ stabilizzazione) | 0 | 3 RDL |

V17.3 serie per seduta: 27 / 22 / 29 / 24 / 27 = 129 (127 senza hold
opzionale). V18: 21 / 15 / 21 / 18 / 18 = 93. La riduzione è intenzionale:
meno sovrapposizione di spinte, meno isolamento di braccia, un solo RDL,
maggior recupero tra Upper B e C. I recuperi dei multiarticolari sono più
lunghi e realistici. Le sedute rimangono orientativamente intorno a un'ora;
con esercizi unilaterali, riscaldamento e code ai macchinari possono durare
più a lungo. Non sono necessari cedimento o test 1RM reali.

## Forma a V

Alternativa di 4 giorni + E opzionale; non sovrapporre alla scheda principale.
Gambe in una seduta completa, con flessione del ginocchio aggiunta per i
femorali. Ridotti dip, pullover, shoulder press e richiamo tecnico finale.
Il programma non è automaticamente superiore per ricomposizione: utile
come blocco temporaneo se desideri maggior priorità a dorso/spalle.

## Equivalenze

Le alternative occupano lo stesso slot. Chest press/panca: spinta orizzontale;
incline press: spinta obliqua; pec deck/croci: adduzione; row: tirata
orizzontale; lat: tirata verticale; lateral raise: abduzione; reverse pec deck:
abduzione orizzontale; preacher/curl: flessione gomito; overhead: estensione
con spalla elevata; leg press/hack: dominante ginocchio; hip thrust: estensione
anca; leg curl: flessione ginocchio. Le varianti non sono identiche per
stabilizzazione, traiettoria o profilo di resistenza. Alcune opzioni vacanza
sono sostituti parziali, non equivalenze biomeccaniche perfette. Se manca
attrezzatura o ancoraggio sicuro, non eseguire il movimento.

## Strength Lab

Epley: carico × (1 + (ripetizioni + RIR)/30). Brzycki: carico ×36/(37 −
ripetizioni equivalenti), mostrata solo fino a 10 rip equivalenti. Epley
ammessa da 3 rip effettive a 15 equivalenti, solo multiarticolari con RIR noto,
ROM completo, tecnica buona, assenza dolore. Affidabilità moderata per ≤10
rip equivalenti senza pre-affaticamento, bassa altrimenti; sono euristiche,
non percentuali statistiche. Esclusi isolamento, elastici, corpo libero,
negative, isometrie e cardio. Il calcolo inverso suggerisce il carico per il
range, arrotondato per difetto in base all'inventario dichiarato.

Esempio test (non dato storico reale): 18 kg per manubrio ×9, RIR 1 →
24 kg per manubrio. Per 10 rip, RIR 2, carico teorico 17,14 kg; con incrementi
2 kg e scelta 16/18, partire da 16. Il test storico dopo pre-affaticamento
non ha un RIR noto e resta un semplice riferimento, non un e1RM utilizzato.
