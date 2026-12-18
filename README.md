# The Pot Game

Un gioco di simulazione rilassante in cui si coltivano piante in vaso che vivono in tempo reale: crescono, hanno sete e vanno concimate anche a gioco chiuso. Si torna per pochi minuti al giorno, come con le piante vere.

- **Tempo reale.** Un giorno di gioco è un giorno vero. Alla riapertura le piante hanno vissuto i giorni trascorsi.
- **Simulazione vera, gioco indulgente.** Lo stato di ogni vaso viene da [fitosim](https://github.com/andrewdotexs/fitosim), il motore agronomico FAO-56 di The Pot. Una pianta trascurata soffre e si riprende.
- **3D realistico.** Una scena piccola e curata: un davanzale, pochi vasi, la luce dell'ora reale.
- **Musica originale.** Una colonna sonora a strati che reagisce a ora, stagione e stato delle piante.
- **Storia leggera.** Raccontata per oggetti trovati, senza interrompere il gioco.

## Stato

Il progetto è in fase di ideazione: non c'è ancora codice. La piattaforma prevista è mobile (iOS e Android, telefoni e tablet). Lo stack proposto è Unity 6 (URP) con un nucleo di simulazione in Rust derivato da fitosim, da confermare con i primi prototipi.

## Documentazione

- [Documento di design](docs/design-document.md): visione, tempo reale, simulazione, grafica, musica, storia, stack, rischi e prossimi passi.
