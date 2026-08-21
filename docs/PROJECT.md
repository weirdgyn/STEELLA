# STEELLA

> **BUILD · CODE · PLAY**  
> *Your console. Your game. Your fun.*

## Visione

STEELLA è un ecosistema aperto per creare sistemi da gioco completi: hardware, firmware, strumenti di sviluppo e giochi. La prima piattaforma usa RP2350B, Game Boy/Game Boy Color e GB Studio, ma questa implementazione dimostra il concetto senza definirne i confini.

STEELLA è intenzionalmente:

- **hardware agnostic** — RP2350B è il primo target, non un vincolo permanente;
- **system agnostic** — GB/GBC è il primo runtime, non l'identità del progetto;
- **tool agnostic** — GB Studio è il primo percorso creativo, ma potranno esistere piattaforme basate su Godot o altri strumenti.

## I tre pilastri

| Principio | Significato | Risultato |
| --- | --- | --- |
| **BUILD** | Hardware aperto, producibile, modificabile e riparabile | Your console |
| **CODE** | Software e toolchain accessibili, dal progetto al dispositivo reale | Your game |
| **PLAY** | Un prodotto piacevole da usare, non una development board in una scatola | Your fun |

Ai tre pilastri si affiancano:

- **Open** — sorgenti hardware, firmware e meccanici disponibili;
- **Accessible** — diversi livelli di DIY, dal componente al dispositivo assemblato;
- **Value** — *the best at the best price*: qualità percepibile, costo controllato e nessuno spreco tecnico;
- **Iterative** — arrivare presto a una Rev.A fisica, imparare e raffinare.

## Naming architecture

- **STEELLA** — ecosistema, brand e piattaforma software;
- **The Distillery** — processo progettuale: selezionare, combinare, semplificare e raffinare idee e tecnologie nel tempo;
- **Moonshine** — nome provvisorio della prima piattaforma hardware;
- **firmware codenames** — nomi casuali assegnati alle milestone secondo [FIRMWARE_NAMING.md](FIRMWARE_NAMING.md).

In sintesi:

> STEELLA is the ecosystem.  
> The Distillery is the process.  
> Moonshine is the first platform.

`Moonshine` conserva bene il carattere DIY, indipendente e da garage engineering, ma resta provvisorio finché il nome della prima piattaforma non verrà congelato.

## The Distillery

La Distillery non crea tecnologia dal nulla. Prende idee e componenti esistenti, identifica ciò che produce valore e ne distilla un sistema coerente:

```text
select → combine → prototype → test → refine → build → use → refine …
```

È contemporaneamente un luogo concettuale per la community e un processo di miglioramento continuo. La metafora non deve trasformarsi in un tema grafico legato agli alcolici: il brand pubblico rimane STEELLA.

## Ecosistema previsto

```text
STEELLA
├── Moonshine (working name)
│   ├── RP2350B
│   ├── GB / GBC runtime
│   └── GB Studio workflow
└── future platforms
    ├── different hardware
    ├── different runtime
    └── different creative tools
```

Ogni piattaforma deve preservare BUILD, CODE e PLAY, pur potendo cambiare completamente hardware e software.

## Direzione software

La prima integrazione deve restare modulare:

1. esecuzione di ROM da microSD;
2. tool PC generico per deploy via USB (`run`, reset, salvataggi e diagnostica);
3. comando **Run on Hardware** in un eventuale fork di GB Studio;
4. protocollo di debug aperto per memoria, registri, breakpoint e stepping;
5. proposta upstream solo dopo una dimostrazione hardware concreta.

L'USB nativa dell'RP2350B è quindi sia alimentazione/programmazione sia interfaccia di sviluppo della piattaforma.

## Stato del progetto

Il repository parte volutamente dalla documentazione. Specifiche, nomi hardware e componenti non ancora verificati sono decisioni di progetto aperte, non promesse di prodotto.
