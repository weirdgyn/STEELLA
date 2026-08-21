# STEELLA Firmware Release Naming Convention

## 1. Scopo

Le versioni del firmware STEELLA usano un numero [Semantic Versioning](https://semver.org/) e, per le milestone significative, un codename casuale. Il numero comunica compatibilità e impatto tecnico; il codename dà identità alla release senza sostituire il versionamento.

Formato canonico:

```text
STEELLA Firmware <MAJOR>.<MINOR>.<PATCH> — <Genus> <Token>
```

Esempio:

```text
STEELLA Firmware 1.0.0 — Parasaurolophus Silentium
```

## 2. Versione numerica

Si usa SemVer:

- **MAJOR** — modifica incompatibile del firmware, delle API o del formato dati;
- **MINOR** — funzionalità compatibile aggiunta;
- **PATCH** — correzione compatibile.

Pre-release e build metadata seguono SemVer, per esempio:

```text
0.3.0-alpha.2
1.1.0-rc.1
1.0.1+moonshine-rev-a
```

Il supporto hardware non va nascosto nel codename. Deve comparire in metadati separati:

```text
Release:       2.3.0
Codename:      Brachiosaurus Minimus
Platform:      Moonshine
Compatibility: Rev.A / Rev.B
```

## 3. Quali release ricevono un codename

Il codename è obbligatorio per:

- ogni release `MAJOR`;
- una milestone `MINOR` dichiarata significativa prima dell'estrazione;
- una prima release pubblica o un'altra milestone di progetto formalmente annunciata.

Le normali patch e minor release restano solo numeriche. Non si assegna un codename retroattivamente per rendere più interessante una release.

## 4. Composizione

Il codename contiene esattamente due token indipendenti:

1. **Genus** — un genere estinto valido o tradizionalmente riconosciuto;
2. **Token** — una parola latina o latineggiante scelta dall'elenco ufficiale.

```text
codename = random(GENERA) + " " + random(TOKENS)
```

Il primo elenco non è limitato ai dinosauri: può includere altri generi estinti come `Smilodon`, `Dunkleosteus`, `Meganeura` o `Anomalocaris`.

Il secondo elenco può contenere aggettivi, sostantivi o altri vocaboli dal buon suono, anche completamente scollegati dalla paleontologia: `Rex`, `Maximus`, `Minimus`, `Ferox`, `Lux`, `Nox`, `Umbra`, `Ferrum`, `Vox`, `Somnium`, `Tempus`, `Mare`, `Ventus`, `Ludus`, `Machina`, `Casus`, `Error`, `Chaos`.

## 5. Regole inderogabili

1. Le due estrazioni sono casuali e indipendenti.
2. La milestone viene dichiarata prima di generare il nome.
3. Il primo risultato valido è definitivo.
4. Un nome non può essere rifiutato perché brutto, ridicolo, poco solenne o semanticamente inadatto.
5. Non si corregge la concordanza grammaticale latina: il secondo termine è un token, non un epiteto zoologico.
6. Non è richiesta né desiderata coerenza semantica, grammaticale, storica o paleontologica.
7. Il nome non deve descrivere dimensione, importanza o funzionalità della release.
8. Una combinazione già usata non può essere riutilizzata, salvo il caso speciale indicato sotto.
9. Gli elenchi ufficiali e il generatore sono versionati nel repository.
10. Cambiare gli elenchi per influenzare un'estrazione già pianificata è vietato.

La regola fondamentale è:

> **Once generated, a codename cannot be rejected. No appeals permitted.**

## 6. Caso speciale: Allosaurus Ludus

`Allosaurus Ludus` è il codename storico della fase `0.0`, precedente al generatore ufficiale:

```text
STEELLA Firmware 0.0 — Allosaurus Ludus
```

Non è stato estratto e non costituisce un precedente per nomi scelti manualmente. I due token restano negli elenchi ufficiali: se la stessa combinazione verrà estratta casualmente in futuro, potrà essere accettata una seconda volta come unica eccezione alla regola di unicità.

## 7. Procedura di assegnazione

1. Stabilire e registrare numero, tipo e scopo della milestone.
2. Congelare la revisione degli elenchi `GENERA` e `TOKENS`.
3. Eseguire una sola volta il generatore ufficiale.
4. Se la combinazione è già presente nel registro, rieseguire automaticamente; non è un veto umano.
5. Salvare nome, versione, data, revisione degli elenchi e origine casuale nel registro.
6. Usare il nome esattamente come registrato in tag, release notes, schermata di boot e documentazione.

Output previsto:

```text
$ steella-codename generate --version 1.0.0

Distilling...

→ Parasaurolophus Silentium

Codename accepted.
No appeals permitted.
```

## 8. Requisiti del generatore

Il generatore ufficiale, previsto in `tools/codename-generator`, deve:

- usare un generatore casuale fornito dal sistema operativo;
- normalizzare e validare entrambi gli elenchi;
- impedire token vuoti, duplicati interni e combinazioni già registrate;
- produrre un output leggibile dalla macchina (`--json`) e uno per esseri umani;
- poter verificare il registro in CI;
- non offrire `--reroll`, filtri semantici, blacklist temporanee o scelta interattiva;
- separare il comando di prova dal comando che registra definitivamente un nome.

Una modalità `sample` può mostrare esempi durante lo sviluppo, ma il suo risultato deve essere marcato chiaramente come non assegnato e non può essere promosso a codename ufficiale.

## 9. Registro

Il registro sarà un file versionato, per esempio `firmware/codenames.json`:

```json
[
  {
    "version": "0.0",
    "codename": "Allosaurus Ludus",
    "assigned": "historical",
    "list_revision": null
  }
]
```

L'assegnazione di una nuova milestone deve entrare nel repository tramite commit o pull request dedicata, così l'estrazione rimane verificabile.

## 10. Esempi non vincolanti

Questi esempi illustrano il tono ma non sono nomi riservati:

```text
Tyrannosaurus Error
Brachiosaurus Minimus
Compsognathus Imperator
Triceratops Casus
Velociraptor Somnium
Ankylosaurus Lux
```

Nessun esempio può essere scelto manualmente per una release futura.
