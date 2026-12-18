# The Pot Game — Documento di design

18 dicembre 2026

## Visione

The Pot Game è un gioco di simulazione rilassante in cui si coltivano piante in vaso che vivono in tempo reale: crescono, hanno sete e vanno concimate anche a gioco chiuso.

Il giocatore torna per pochi minuti al giorno, come farebbe con le piante vere sul proprio balcone. La colonna sonora originale è parte dell'esperienza quanto la simulazione.

- **Genere:** simulazione contemplativa, sessioni brevi e ricorrenti. Piattaforma principale: mobile, su iOS e Android, telefoni e tablet.
- **Tono:** calmo, senza timer ansiogeni, senza punteggi, senza fallimento definitivo.
- **Riferimento d'esperienza:** la cura quotidiana di una pianta reale, non un gestionale da ottimizzare.

## Pilastri di design

Cinque principi decidono ogni scelta successiva; quando due idee confliggono, vince quella che li rispetta.

1. **Il tempo è reale.** Un giorno di gioco è un giorno vero. Niente acceleratori, niente attese da saltare a pagamento.
2. **La simulazione è vera, il gioco è indulgente.** I numeri vengono da fitosim. Le conseguenze sono ammorbidite: una pianta trascurata soffre e si riprende, non sparisce.
3. **Si legge la pianta, non l'interfaccia.** Foglie che perdono turgore, terriccio che schiarisce, vaso che pesa meno. Gli strumenti di misura arrivano dopo, come aiuto.
4. **La musica è metà del gioco.** La colonna sonora reagisce a ora, stagione e stato delle piante. Il silenzio è ammesso.
5. **Poco, fatto bene.** Un luogo solo, poche specie, qualità visiva alta. Il realismo 3D è sostenibile solo con un ambito piccolo.

## Loop di gioco

Una sessione dura da due a cinque minuti e consiste nel guardare le piante, capire di cosa hanno bisogno e prendersene cura.

**Nella sessione**

- Osservare: aspetto delle foglie, colore del terriccio, peso del vaso, acqua nel sottovaso.
- Agire: annaffiare, concimare, spostare verso la luce, potare o raccogliere, rinvasare.
- Restare: ascoltare, guardare la luce che cambia. Non fare nulla è un modo valido di giocare.

**Nelle settimane**

- Nuove specie, vasi e substrati. Le miscele di substrato sono già un sistema di fitosim (`compose_substrate`).
- Strumenti che allungano l'autonomia: sottovaso, vaso con riserva, irrigazione a goccia. Sono la progressione naturale di un gioco in tempo reale.
- Strumenti di misura: sonda di umidità, misuratore di EC e pH.

**Nei mesi**

- Le stagioni reali cambiano luce, temperatura e ritmo di crescita.
- Un diario tiene memoria di ogni pianta: semina, fioriture, raccolti, foto nel tempo.

**Il ritorno dopo un'assenza** apre con un breve riepilogo: cosa è cresciuto, cosa ha sofferto, in time-lapse e con la musica. È il momento più caratteristico del gioco.

## Tempo reale

Alla riapertura il gioco calcola il tempo trascorso dall'ultimo salvataggio e fa avanzare ogni vaso giorno per giorno, come se il gioco fosse rimasto acceso.

**Meccanica**

- Il salvataggio registra l'istante (UTC) e lo stato completo di ogni vaso.
- Al ritorno, il motore esegue un passo per ogni giorno mancante. fitosim lavora già a passi giornalieri o a blocchi di ore: un anno di assenza sono 365 passi per vaso, un costo trascurabile.
- Lo stato di ogni giorno saltato viene conservato in forma ridotta per il riepilogo in time-lapse.
- Un orologio di sistema portato indietro non fa regredire le piante: un intervallo negativo vale zero.

**Da dove viene il meteo dei giorni saltati**

| Fonte | Vantaggio | Limite |
| --- | --- | --- |
| Stanza interna (modello `Room` di fitosim) | Nessuna rete, clima stabile, pochi parametri | Meno varietà, niente pioggia |
| Clima sintetico per stagione e latitudine | Funziona offline, stagioni credibili | Non è il tempo che il giocatore vede dalla finestra |
| Meteo reale della località del giocatore | Massima immedesimazione: piove fuori, piove nel gioco | Rete, permesso di posizione, costo del servizio, dati mancanti |

La proposta è partire dalla stanza interna con la luce di una finestra, e aggiungere il balcone con meteo reale come seconda ambientazione.

**Regole di indulgenza**

- Una pianta senz'acqua passa per stress, appassimento e quiescenza. Dalla quiescenza si recupera con cure e tempo.
- La morte definitiva, se esiste, arriva solo dopo un'assenza molto lunga ed è una scelta da prendere (vedi Domande aperte).
- Gli strumenti di autonomia coprono le assenze previste: una settimana di vacanza non deve costare una pianta.
- Su mobile, una notifica al giorno al massimo, disattivabile, mai allarmista.

**Il problema dell'inizio**

La crescita reale è lenta: un basilico impiega settimane. La prima sessione deve dare comunque qualcosa da fare e da guardare. Il giocatore inizia quindi con alcune piante già avviate a stadi diversi e con una specie rapida da seminare subito.

## Simulazione

[fitosim](https://github.com/andrewdotexs/fitosim) fornisce lo stato idrico e chimico di ogni vaso; il gioco aggiunge sopra tutto ciò che riguarda l'aspetto della pianta e le regole di gioco.

fitosim (versione 0.49.0, licenza MIT) è una libreria Python ≥ 3.12 senza dipendenze esterne, con 1150 test. Modella il singolo vaso domestico su scala giornaliera secondo lo standard FAO-56 esteso.

**Dallo stato di fitosim a ciò che il giocatore vede**

| Grandezza in fitosim | Segnale nel gioco |
| --- | --- |
| Acqua disponibile nel substrato | Turgore delle foglie, colore del terriccio, peso del vaso |
| Acqua nel sottovaso | Livello visibile nel sottovaso |
| Concentrazione salina (EC) | Punte delle foglie bruciate, crosta bianca sul terriccio |
| pH e nutrizione (Kn) | Colore delle foglie, ingiallimenti |
| Luce utile (DLI) | Portamento: pianta compatta o filata verso la finestra |
| Fenologia a gradi-giorno | Stadio di crescita, fioritura |
| Copertura e altezza della chioma | Dimensioni del modello 3D |
| Allerte (cinque categorie, tre severità) | Base per suggerimenti e per la musica |

**Cosa fitosim non copre e va scritto nel gioco**

- La forma della pianta: quante foglie, dove, come si piegano.
- Le regole di sofferenza, quiescenza e recupero.
- Potatura, raccolto, rinvaso come azioni di gioco.
- Parassiti e malattie, se mai entreranno.

**Integrazione: il nodo è che fitosim è Python**

Nessun motore 3D tra quelli considerati esegue Python in modo nativo e distribuibile su tutte le piattaforme.

| Strada | Quando va bene | Costo |
| --- | --- | --- |
| fitosim in un processo Python accanto al gioco | Prototipi su PC | Non adatta a mobile e console; distribuzione fragile |
| Python incorporato nel gioco (PyO3 con Rust) | Solo PC, con Bevy o con un nucleo Rust | Interprete Python dentro il pacchetto; escluso mobile e web |
| Port del sottoinsieme necessario in Rust, con interfaccia C | Qualsiasi motore e piattaforma | Due codebase da tenere allineate |
| Port nel linguaggio del motore (C#, GDScript) | Un solo motore | Stesso doppio mantenimento, senza portabilità |

La proposta è la terza: un nucleo `fitosim-core` in Rust, limitato ai moduli che servono al gioco (bilancio, ET indoor, fisica del vaso, sottovaso, nutrienti, fenologia, chioma, luce, allerte).

- La libreria Python resta il riferimento scientifico.
- Il port si verifica con traiettorie di riferimento: fitosim Python simula scenari di mesi, esporta gli stati giornalieri, e i test Rust devono riprodurli entro una tolleranza.
- Il gioco fissa una versione precisa di fitosim. fitosim è passata dalla 0.31 alla 0.49 tra settembre e dicembre 2026: il gioco non deve inseguire ogni rilascio.
- Un nucleo Rust con interfaccia C si usa da Bevy, Godot, Unity e Unreal. La scelta del motore diventa reversibile.

Per i primi prototipi basta la prima strada: fitosim così com'è, guidata dall'orologio di sistema.

## Grafica

Il realismo 3D è raggiungibile perché la scena è piccola e controllata: un davanzale, pochi vasi, una finestra. La parte difficile sono le piante che crescono.

**Scena**

- Un solo ambiente al lancio, curato come una natura morta: materiali fotorealistici per terracotta, terriccio, legno, vetro.
- Luce dall'orologio reale: ora del giorno e stagione determinano posizione e colore del sole.
- Camera vicina, poca profondità di campo, movimenti lenti.

**Vincoli del mobile**

- Illuminazione precalcolata per le ore del giorno, con poche luci dinamiche. Il realismo viene da materiali, texture e luce cotta, non da effetti in tempo reale.
- 30 fotogrammi al secondo bastano per una scena quasi ferma e risparmiano batteria e calore, che contano in un gioco da lasciare aperto.
- Schermo verticale e una mano sul telefono, inquadratura più ampia e anche orizzontale sul tablet. Gesti diretti: inclinare l'annaffiatoio, toccare il terriccio, sollevare il vaso.
- Pacchetto contenuto: poche texture grandi e riusate.

**Piante**

Una pianta realistica che cresce è un modello che cambia ogni giorno e reagisce allo stato del vaso. Tre approcci:

| Approccio | Qualità | Lavoro per specie |
| --- | --- | --- |
| Modelli scolpiti per stadio (5–8 stadi), con transizione | Alta e prevedibile | Alto, ogni stadio a mano |
| Generazione procedurale a organi (fusto, nodi, foglie) guidata da parametri | Variabile, ogni pianta è unica | Alto all'inizio, poi basso per specie simili |
| Ibrido: struttura procedurale, foglie e fiori scolpiti | Alta | Medio |

La proposta è l'ibrido. La struttura segue età, altezza e copertura della chioma date dalla simulazione; foglie e fiori sono asset scolpiti o fotogrammetrici.

Lo stato del vaso agisce sul modello attraverso lo shader e la posa:

- Stress idrico: le foglie si abbassano e perdono volume.
- Carenze e pH: il colore vira verso il giallo.
- Salinità: i margini delle foglie imbruniscono.
- Poca luce: internodi più lunghi, pianta inclinata verso la finestra.

Tre specie al lancio sono un obiettivo realistico per una persona sola.

## Musica e audio

La colonna sonora originale è scritta a strati che il gioco combina in base a ora, stagione e stato delle piante, così che sessioni brevi e quotidiane non suonino mai uguali.

- **Composizione a stem.** Ogni brano è consegnato come tracce separate che entrano ed escono. Una sessione di tre minuti ogni giorno renderebbe insopportabile un brano lineare che riparte sempre dall'inizio.
- **Cosa guida la musica.** Ora del giorno e stagione scelgono il brano e la tonalità emotiva. Lo stato del giardino apre o chiude strati: un giardino in salute suona più pieno.
- **Il giardino come arrangiamento (idea da provare).** Ogni specie porta uno strumento o un motivo. Aggiungere una pianta cambia la musica.
- **Ambiente.** Acqua versata, terriccio, pioggia sui vetri, suoni della stanza e della strada secondo l'ora. Registrazioni reali.
- **Silenzio.** Pause lunghe tra i brani. Il gioco può restare aperto come sottofondo.
- **Strumento.** Un middleware come FMOD Studio permette di costruire e provare la musica adattiva senza scrivere codice, e si integra con tutti i motori considerati (in Godot e Bevy tramite plugin della comunità). Le condizioni di licenza vanno verificate prima di adottarlo.

## Storia

La storia arriva attraverso oggetti trovati e non interrompe mai il gioco: chi la ignora non perde nulla.

Tre cornici possibili:

- **L'eredità.** Il giocatore riceve i vasi di una persona cara. Etichette scritte a mano, un quaderno di appunti, bustine di semi annotate raccontano chi li curava. Ogni pianta portata a fioritura sblocca una pagina.
- **La nuova casa.** Un appartamento vuoto e un davanzale. La storia è quella del giocatore che mette radici, raccontata dal diario che il gioco compila.
- **Il vicinato.** Biglietti e talee scambiati con vicini che non si vedono mai. Ogni vicino introduce una specie.

La proposta è l'eredità: dà un motivo emotivo alla cura, giustifica le piante già avviate all'inizio e si racconta tutta per oggetti. Il ritmo è quello delle stagioni reali: pochi frammenti al mese.

## Stack tecnologico

La proposta è Unity 6 con la pipeline URP per scena, grafica e audio, con il nucleo di simulazione in Rust. Con il mobile come piattaforma principale, Unity è il motore più maturo; Godot è l'alternativa gratuita; Bevy è escluso per l'immaturità su mobile.

La decisione si conferma con il prototipo visivo su un telefono vero di fascia media (vedi Prossimi passi). HDRP, la pipeline più realistica di Unity, non gira su mobile: il confronto reale è tra URP e il renderer mobile di Godot.

**Confronto**

|  | [Godot 4.8](https://godotengine.org/) | [Unity 6.3 LTS](https://unity.com/products/pricing-updates) | [Bevy 0.20](https://bevy.org/news/bevy-0-20/) | Unreal 5 |
| --- | --- | --- | --- | --- |
| Linguaggio | GDScript, C#, Rust via estensione | C# | Rust | C++, Blueprint |
| Editor visuale | Sì, leggero | Sì, il più completo | No: scene e materiali da codice | Sì, pesante |
| 3D realistico su scena piccola | Buono | Molto buono (HDRP su PC) | Buono come renderer, costoso da rifinire senza editor | Il migliore |
| Nucleo fitosim in Rust | Estensione nativa | Plugin nativo via interfaccia C | Diretto, stesso linguaggio | Libreria nativa |
| Audio adattivo | FMOD via plugin della comunità | FMOD e Wwise ufficiali | Plugin della comunità | FMOD e Wwise ufficiali |
| Mobile | Sì | Sì, il più maturo | Possibile, immaturo | Sì, pacchetti grandi |
| Asset pronti (vasi, materiali, piante) | Pochi nel suo store, formati standard importabili | Asset Store molto ampio | Nessuno store | Marketplace ampio, Quixel |
| Costo | Gratuito, licenza MIT | Gratuito sotto 200.000 $ di ricavi annui, poi Pro a 2.310 $ l'anno per postazione | Gratuito, licenza MIT o Apache | Royalty oltre una soglia di ricavi (da verificare) |
| Stabilità | Rilasci regolari, compatibili nella serie 4 | LTS | Versione 0.x: modifiche incompatibili a ogni rilascio, ogni tre o quattro mesi | Stabile |

Versioni e prezzi al 18 dicembre 2026, da risultati di ricerca e non dalle pagine ufficiali lette per intero: da ricontrollare prima di decidere.

**Perché Unity**

- Su iOS e Android ha gli strumenti più rodati: profilazione sul dispositivo, gestione delle varianti di shader, copertura dei telefoni, notifiche locali.
- URP è pensata per il mobile e arriva a un buon realismo su una scena piccola con luce precalcolata.
- L'Asset Store accorcia il lavoro su materiali e oggetti di scena.
- FMOD ha un'integrazione ufficiale, anche su mobile.
- Il nucleo Rust si collega come plugin nativo: libreria statica su iOS, libreria condivisa su Android.
- Il costo è lavorare in C# e dipendere dalle condizioni commerciali di Unity, che nel 2023 aveva annunciato e poi ritirato una tariffa per installazione.

**Quando scegliere Godot**

- Il prototipo visivo sul telefono mostra che il suo renderer mobile raggiunge il realismo voluto.
- Conta non avere costi né condizioni di licenza che possano cambiare.
- Si accetta di costruire da sé parte di ciò che Unity offre pronto su mobile, e un'integrazione FMOD mantenuta dalla comunità.
- Il nucleo in Rust è indipendente dal motore: il passaggio dall'uno all'altro resta possibile.

**Quando scegliere Bevy**

- Scrivere in Rust e costruire i propri strumenti è parte del piacere del progetto.
- Simulazione e gioco condividono linguaggio e tipi, senza confine tra i due.
- Il costo è alto proprio dove questo gioco è più esigente: rifinire l'aspetto senza editor, aggiornare il codice a ogni rilascio, costruire da sé ciò che altrove è pronto.

**Perché non Unreal**

Dà il realismo migliore, ma è sovradimensionato per un davanzale: progetto pesante, pacchetti grandi, C++ o Blueprint, poco adatto a un gioco piccolo da aprire due minuti al giorno.

## Rischi

Il rischio maggiore non è il motore ma le piante 3D realistiche che crescono: è lì che va speso il primo prototipo.

| Rischio | Perché pesa | Come ridurlo |
| --- | --- | --- |
| Piante realistiche che crescono e reagiscono | Nessun motore le fornisce pronte; ogni specie è lavoro di modellazione e di codice | Prototipo dedicato su una specie prima di ogni altra cosa; tre specie al lancio |
| Inizio lento | In tempo reale i primi giorni mostrano poco | Piante già avviate, una specie rapida, riepilogo in time-lapse |
| Assenze punite | Piante morte dopo una vacanza fanno abbandonare il gioco | Quiescenza al posto della morte, strumenti di autonomia |
| Simulazione illeggibile | fitosim è ricca: sali, pH, EC. Il giocatore può non capire cosa sbaglia | Segnali visivi chiari, diario che spiega, strumenti di misura sbloccabili |
| Doppio mantenimento di fitosim | Python e Rust divergono mentre fitosim evolve | Versione fissata, sottoinsieme minimo, test su traiettorie di riferimento |
| Ambito per una persona sola | 3D realistico, musica, simulazione e storia insieme | Una scena, tre specie, storia per oggetti; tutto il resto dopo il lancio |

## Prossimi passi

Quattro prototipi brevi rispondono alle domande che il documento lascia aperte, prima di scrivere il gioco vero.

1. **Prototipo del tempo (senza grafica).** fitosim in Python, un vaso, orologio di sistema, salvataggio e recupero dei giorni saltati, da riga di comando. Va usato per due settimane vere: dice se il ritmo reale è piacevole e quali regole di indulgenza servono.
2. **Prototipo visivo.** Un vaso su un davanzale in Unity URP, con materiali realistici e luce guidata dall'ora reale, provato su un telefono di fascia media. Dice quanto realismo regge il mobile, con quali consumi. La stessa scena in Godot, se si vuole confrontare.
3. **Prototipo della pianta.** Una specie che cresce per stadi e si affloscia per sete, guidata da valori finti. È il rischio maggiore e decide l'approccio alle piante.
4. **Prototipo musicale.** Un brano in tre o quattro stem che reagisce a ora e stato del vaso.
5. **Nucleo Rust.** Port del sottoinsieme di fitosim con i test su traiettorie di riferimento, solo dopo che i prototipi 1 e 2 hanno confermato direzione e motore.
6. **Fetta verticale.** Una scena, una specie, un brano, il ciclo completo dalla semina al ritorno dopo un'assenza.

## Domande aperte

- [ ] Piattaforma principale: mobile, deciso il 18 dicembre 2026. Escono iOS e Android, con i tablet supportati.
- [ ] Esperienza attuale con motori di gioco e modellazione 3D, e chi realizza gli asset.
- [ ] Prima ambientazione: interno con finestra o balcone? Il meteo reale della località entra nel gioco?
- [ ] Le piante possono morire in modo definitivo?
- [ ] Quali specie al lancio? Conviene sceglierle tra quelle già calibrate in fitosim e nel catalogo di The Pot.
- [ ] Rapporto con The Pot: stesso catalogo di specie e substrati? Il gioco può rispecchiare i vasi reali del giocatore?
- [ ] Modello commerciale: gioco a pagamento una volta sola, senza acquisti legati all'attesa?
- [ ] Quanta musica al lancio e in che forma: brani a stem, durata complessiva, strumenti.

## Fonti

- [fitosim, README](https://github.com/andrewdotexs/fitosim) (letto per intero)
- [Bevy 0.20](https://bevy.org/news/bevy-0-20/), [Godot 4.8](https://www.gamingonlinux.com/2026/12/godot-4-8-is-out-with-built-in-3d-trails-and-texture-streaming-to-save-vram/), [prezzi Unity](https://unity.com/products/pricing-updates) (da risultati di ricerca)
