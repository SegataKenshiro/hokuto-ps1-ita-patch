# Hokuto no Ken (PlayStation) — Traduzione italiana

Patch di traduzione in italiano di **Hokuto no Ken** per PlayStation (Banpresto, 1996, SLPS-00369),
il picchiaduro di Ken il guerriero uscito solo in Giappone.

La modalità storia racconta una vicenda originale in sei capitoli, con scene animate **solo
parlate**: nel gioco non c'è nemmeno una riga di testo da leggere. La patch aggiunge i
**sottotitoli in italiano** a ogni battuta e traduce tutte le scritte del gioco.

**Versione 1.0 — 6 dicembre 2026.** La patch si scarica dalla pagina [Releases](../../releases)
oppure dalla cartella [`patch`](patch).

| | | |
|---|---|---|
| ![Titolo](immagini/01-titolo.png) | ![Menu](immagini/02-menu.png) | ![Capitolo](immagini/03-capitolo.png) |
| ![Storia](immagini/04-storia.png) | ![VS](immagini/05-vs.png) | ![Lotta](immagini/06-lotta.png) |
| ![Continui](immagini/07-continui.png) | ![Password](immagini/08-password.png) | ![Titoli di coda](immagini/09-crediti.png) |

## Cosa serve

Il disco giapponese in formato bin/cue, una sola traccia:

```
Hokuto no Ken (Japan).cue
Hokuto no Ken (Japan).bin
```

| | |
|---|---|
| Dimensione | 390.098.016 byte |
| CRC32 | `3EF31153` |
| MD5 | `3ED615D8FB159E3034A3D45EAD85B6F3` |
| SHA-1 | `A2D925EA4A8C002131237ABDFDFCA19188A546B2` |

Il disco non è incluso e non lo sarà mai.

## Come applicare

1. Applica il file `.xdelta` al `.bin` con un programma per patch xdelta
   ([Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), Delta Patcher, oppure da riga di
   comando `xdelta3 -d -s "Hokuto no Ken (Japan).bin" patch.xdelta "Hokuto no Ken (Japan) (Italiano).bin"`).
2. Il risultato è il disco italiano:

| | |
|---|---|
| Dimensione | 390.700.128 byte |
| CRC32 | `DEC118F9` |
| MD5 | `FD844958EEB063C73FB2297F876D96F9` |
| SHA-1 | `53EC19F764F514FB76A61DF9D7F17874224D67F3` |

3. Usa il file `.cue` italiano che trovi nello zip della release, oppure scrivine uno così:

```
FILE "Hokuto no Ken (Japan) (Italiano).bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

Il disco italiano è un po' più lungo dell'originale: è normale.

Provata con l'emulatore Mednafen. Il disco è pensato per funzionare anche su PlayStation vera
(masterizzato), ma non è ancora stato provato su hardware originale: segnalazioni benvenute nelle
[Issues](../../issues).

## Cosa è tradotto

- **Sottotitoli** su tutte le scene parlate dei sei capitoli e del finale: le voci restano quelle
  originali giapponesi, i sottotitoli compaiono sotto le immagini insieme a ogni battuta.
- I cartelli dei capitoli («Capitolo 2 — Il Nanto risorge» e gli altri).
- Menu del titolo, modalità, opzioni, «Premi start».
- La schermata delle password con i nomi dei punti di pressione e «Colpisci i punti di pressione!».
- La lotta: i nomi dei lottatori, la barra (Vita, Tecnica, Carica, Aura), la schermata VS,
  Vincitore, Continui? Sì/No, Pausa.
- I titoli di coda, rifatti in italiano, e «Fine» al posto dell'ideogramma finale.
- La riga del copyright sotto il titolo.

Le password funzionano come nel gioco originale.

## Il testo

La cartella [`testo`](testo) contiene il testo italiano:

- `capitolo-1.txt` … `capitolo-6.txt` — tutti i sottotitoli, nell'ordine in cui compaiono.
- `lottatori.txt` — i nomi dei lottatori.
- `titoli-di-coda.txt` — i titoli di coda.

## Note tecniche

- Le scene della storia sono immagini fisse con le voci: un piccolo programma aggiunto al gioco
  riconosce quale battuta sta partendo e disegna il sottotitolo giusto sotto l'immagine.
- Le scritte disegnate sono ricomposte negli stessi file, con lo stesso stile dell'originale.
- I titoli di coda sono ridisegnati con lo stesso sistema del gioco (quadratini 8×8 che scorrono).

## Crediti

(C)2026 Ita Translation: Segata Kenshiro

Opera amatoriale gratuita, non affiliata a Banpresto, Bandai Namco, Toei Animation né ai titolari
dei diritti di Hokuto no Ken.
