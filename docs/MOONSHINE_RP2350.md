# Moonshine — piattaforma RP2350B

> Working name per la prima piattaforma hardware dell'ecosistema STEELLA.

## Obiettivo

Console portatile aperta, economica e tascabile, progettata attorno a RP2350B (QFN-80). Il primo target è l'esecuzione a piena velocità di giochi Game Boy e Game Boy Color, inclusi titoli creati con GB Studio.

La piattaforma deve essere un prodotto piacevole da usare e una destinazione hardware di sviluppo, non soltanto un emulatore racchiuso in una scocca.

## Architettura corrente

| Blocco | Direzione attuale | Stato |
| --- | --- | --- |
| MCU | RP2350B QFN-80 | scelto |
| Memoria esterna | PSRAM, obiettivo indicativo 8 MiB | da validare |
| Display finale | 4\", 480×320, preferibilmente IPS, famiglia ST7796 | candidato |
| Interfaccia display | SPI da misurare; 8080 8-bit come alternativa prestazionale | decisione sperimentale |
| Touch | capacitivo I²C; controller astratto (es. FT6336U/GT911) | opzionale/candidato |
| Storage | microSD per ROM, asset e salvataggi | previsto |
| Input | D-pad, A/B/X/Y, Start/Select, L/R; analogico traducibile in digitale | previsto |
| Audio | codec/DAC o amplificatore dedicato, speaker e cuffie | da congelare |
| Alimentazione | Li-Po 1S, USB-C, power path e misurazione batteria | da congelare |
| Sviluppo | USB nativa, SWD e UART/debug accessibili | requisito |

## Strategia display

### Banco iniziale

Il display Newhaven `NHD-2.4-240320CF-BSXV-F` già disponibile può fare da development mule a costo quasi nullo:

- 2,4\", 240×320;
- controller ST7789VI;
- SPI;
- FPC 20 pin, passo 1,0 mm;
- breakout FPC verso pin discreti;
- driver della retroilluminazione dedicato con PWM.

Serve per sviluppare una HAL pulita, misurare SPI/DMA, scaling e frame pacing. Non sostituisce il test del display finale.

### Target 4 pollici

Un modulo ST7796 + touch capacitivo FT6336U via I²C è il candidato più rapido per un prototipo completo da banco. Un bare panel ST7796 con FPC accessibile resta più rappresentativo della motherboard finale e permette di provare il bus 8080.

La scelta SPI/8080 non va fatta per principio. Va misurata con il carico reale GB/GBC:

- framebuffer nativo 160×144 a circa 59,7 Hz;
- scaling verso 480×320;
- DMA/PIO;
- aggiornamenti parziali e dirty rectangles;
- tearing, latenza e frame pacing percepiti.

SPI vince se offre un'esperienza indistinguibile con meno GPIO, routing e complessità. In caso contrario si passa a 8080 8-bit.

### Integrazione meccanica FPC

- sul banco, top-contact/bottom-contact è secondario se la breakout espone correttamente tutti i pin;
- sulla motherboard, con contatti del flat rivolti verso il retro del display e piega a 180°, è naturale un connettore contacts-on-top;
- raggio minimo di piega: almeno 3× lo spessore del cavo, obiettivo 5× dove possibile;
- uno slot nel PCB vicino allo ZIF può usare lo spessore della scheda per guidare la curva senza aumentare lo stack;
- bordo fresato arrotondato, rame tenuto lontano dal taglio e accesso manutentivo allo ZIF.

## Software ed emulazione

I candidati iniziali restano:

- **GB-RP2350 (Rust)** — adattabilità elevata e driver display modulari;
- **PicoPeanutGB / Walnut-CGB (C/C++)** — base matura, con porting del layer video;
- **RetroJam / PiconesPlus** — interessante per una futura espansione multipiattaforma, ma più complesso.

La pipeline grafica deve essere indipendente dal controller:

```text
display
├── ST7789_SPI       # development mule
├── ST7796_SPI       # prototipo rapido
└── ST7796_8080      # candidato motherboard
```

API concettuale minima:

```text
display_init()
display_set_window(x, y, width, height)
display_write_pixels(data, count)
display_present()
```

## Integrazione GB Studio

Roadmap incrementale:

1. esportazione ROM e avvio da microSD;
2. deploy via USB con un tool generico, indipendente da GB Studio;
3. integrazione **Run on Hardware**;
4. debug remoto: memoria, registri, breakpoint, watchpoint, step istruzione/frame;
5. telemetria hardware: FPS, frame time, carico emulatore, banda PSRAM, tempo DMA LCD, underrun audio, batteria e temperatura.

Il protocollo non deve incorporare assunzioni GB/RP2350 quando non necessarie, così da poter supportare future piattaforme STEELLA.

## Cartucce originali — estensione proposta

Un lettore per cartucce GB/GBC è tecnicamente compatibile con RP2350B e collegherebbe hardware originale, emulazione e nuovi giochi GB Studio.

Approccio consigliato:

1. alimentazione controllata dello slot con load switch, current limit ed ESD;
2. level shifting tra cartuccia 5 V e logica 3,3 V;
3. lettura header e identificazione MBC;
4. dump ROM in PSRAM o su microSD;
5. import/export dei salvataggi, con protezioni esplicite in scrittura;
6. supporto RTC per MBC3.

Il costo è soprattutto in GPIO, level shifting e volume meccanico. Per Rev.A può essere uno slot completo oppure un header di espansione, dopo la verifica della disponibilità stabile del connettore a 32 pin.

## Alimentazione

La precedente ipotesi `TP4056 + LDO` non è più sufficiente come architettura di riferimento. La console richiede almeno:

- caricatore Li-Po 1S con vero power path;
- funzionamento sicuro durante la ricarica;
- protezioni e gestione termica;
- rail 3,3 V dimensionata per RP2350B, memoria, display, SD e audio;
- controllo della retroilluminazione;
- misura di tensione e, se utile, corrente/SoC;
- spegnimento controllato e consumo a riposo molto basso.

La scelta del PMIC e del convertitore resta aperta fino alla definizione del budget di potenza e dei picchi di corrente reali.

## Percorso di prototipazione

1. Pico LiPo 2 + display Newhaven ST7789;
2. HAL display, DMA/PIO, scaling e benchmark;
3. modulo 4\" ST7796 per display/touch/SD;
4. integrazione emulatore, input, audio e USB loader;
5. bare panel e confronto SPI vs 8080;
6. test PCB con alimentazione e memoria definitive;
7. motherboard Rev.A e prima scocca fisica;
8. misure, feedback e Rev.B.

## Principio di convergenza

La priorità è arrivare a una Rev.A reale, anche imperfetta. Ogni scelta deve essere verificata sul banco prima di diventare un vincolo della motherboard.
