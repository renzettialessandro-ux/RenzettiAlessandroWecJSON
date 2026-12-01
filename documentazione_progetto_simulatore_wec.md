# Documentazione Tecnica: Simulatore di Gara WEC (Java)

## 1. Obiettivi del Progetto

L'obiettivo del progetto è sviluppare un'applicazione desktop in **Java** dotata di interfaccia grafica (`GuiWEC`) che permetta di configurare e simulare una gara automobilistica basata sul campionato **FIA World Endurance Championship (WEC)**.

### Funzionalità principali

1. **Selezione del Tracciato:** L'utente può scegliere uno dei circuiti del calendario WEC caricati da file JSON/API, impostando il numero di giri da disputare.

2. **Gestione delle Vetture:** L'utente può visualizzare le auto delle categorie **Hypercar** e **LMGT3** e selezionare i partecipanti alla gara.

3. **Simulazione della Corsa:** Il sistema gestisce lo svolgimento della gara sul tracciato selezionato, monitorando lo stato delle vetture (`stato`) e aggiornando i risultati nell'interfaccia grafica.

## 2. Architettura Ibrida: API TheSportsDB + File JSON Locali

Poiché il piano gratuito dell'API **TheSportsDB** (chiave `123`, ID lega WEC `4413`) restituisce i dati anagrafici di scuderie e circuiti ma non include tutte le specifiche tecniche necessarie alla simulazione (come lunghezza esatta, curve, regolamento o motore), l'applicazione utilizza un'**architettura ibrida**:

- **API TheSportsDB (Dati online):** Utilizzata per recuperare e verificare gli identificativi ufficiali delle scuderie (`idTeam`), dei circuiti (`idVenue`), i loghi e le immagini delle vetture.

- **File JSON Locali (`tracciati.json` e `auto.json`):** Strutturati direttamente sugli attributi delle classi Java `Tracciato` e `Auto`, consentono una deserializzazione diretta (tramite librerie come **Gson** o **Jackson**) senza necessità di classi contenitore complesse.

## 3. Specifiche delle API WEC (TheSportsDB)

- **Base URL:** `https://www.thesportsdb.com/api/v1/json/123/`

- **ID Lega WEC:** `4413`

- **Formato dati:** `JSON`

### 3.1 Endpoint utilizzati

| **Scopo**                     | **Endpoint**           | **Parametri**     | **Campi JSON collegati alle classi Java**                                          |
| ----------------------------- | ---------------------- | ----------------- | ---------------------------------------------------------------------------------- |
| **Elenco scuderie WEC**       | `lookup_all_teams.php` | `?id=4413`        | `idTeam`, `strTeam` $\rightarrow$ `scuderia`                                       |
| **Dettagli e foto auto/team** | `lookupteam.php`       | `?id={idTeam}`    | `strFanart1`, `strBadge`, `strDescriptionEN`                                       |
| **Dettagli tracciato**        | `lookupvenue.php`      | `?id={idVenue}`   | `idVenue`, `strVenue` $\rightarrow$ `circuito`, `strCountry` $\rightarrow$ `paese` |
| **Calendario gare WEC**       | `eventsseason.php`     | `?id=4413&s=2026` | `strEvent` $\rightarrow$ `gara` *(max 15 sessioni con chiave gratuita)*            |

## 4. Progettazione delle Classi (Diagramma UML)

Il progetto è articolato in **3 classi principali**, progettate per separare la gestione dell'interfaccia grafica (`GuiWEC`) dal modello dati e dalla logica della corsa (`Auto` e `Tracciato`).

```
+-----------------------------------+
|              GuiWEC               |
+-----------------------------------+
| - Componenti grafici (Swing/FX)   |
| - tracciati: List<Tracciato>      |
| - autoDisponibili: List<Auto>     |
+-----------------------------------+
| + main(args: String[]): void      |
| + caricaDatiJson(): void          |
| + aggiornaInterfaccia(): void     |
+-----------------------------------+
          |               |
          | usa           | usa
          v               v
+-------------------+   +-----------------------------------+
|       Auto        |   |             Tracciato             |
+-------------------+   +-----------------------------------+
| - idTeam: String  |   | - gara: String                    |
| - categoria: String|  | - idVenue: String                 |
| - scuderia: String|   | - circuito: String                |
| - auto: String    |   | - paese: String                   |
| - regolamento: String| | - lunghezza_km: String            |
| - motore: String  |   | - curve: int                      |
| - stato: String   |   | - auto: Auto                      |
+-------------------+   | - nGiri: int                      |
| + getters/setters |   +-----------------------------------+
| + toString()      |   | + avviaSimulazione(): void        |
+-------------------+   | + calcolaTempoGiro(): double      |
          ^             | + getters/setters                 |
          |             +-----------------------------------+
          | 1..* (gestita in gara)
          +-----------------------+
```

## 5. Struttura dei File JSON Compatibili con le Classi

Affinché le librerie Java mappino automaticamente i file senza classi recipiente aggiuntive, i due JSON devono essere strutturati come array diretti corrispondenti agli attributi delle classi:

### Esempio `tracciati.json` $\rightarrow$ `List<Tracciato>`

```
[  {    "gara": "6 Hours of Imola",    "idVenue": null,    "circuito": "Autodromo Internazionale Enzo e Dino Ferrari",    "paese": "Italy",    "lunghezza_km": "4.909",    "curve": 19,    "nGiri": 20  },  {    "gara": "6 Hours of Monza",    "idVenue": "27575",    "circuito": "Autodromo Nazionale Monza",    "paese": "Italy",    "lunghezza_km": "5.793",    "curve": 11,    "nGiri": 20  }]
```

### Esempio `auto.json` $\rightarrow$ `List<Auto>`

```
[  {    "idTeam": "137217",    "categoria": "Hypercar",    "scuderia": "Toyota Gazoo Racing WEC",    "auto": "Toyota GR010 Hybrid",    "regolamento": "LMH",    "motore": "3.5L V6 Biturbo Ibrido",    "stato": "Pronta"  },  {    "idTeam": "143474",    "categoria": "LMGT3",    "scuderia": "Vista AF Corse",    "auto": "Ferrari 296 GT3",    "regolamento": "GT3",    "motore": "3.0L V6 Biturbo",    "stato": "Pronta"  }]
```

## 6. Fasi di Realizzazione del Progetto

1. **Fase 1 — Creazione del Model (`Auto.java` e `Tracciato.java`):** Implementare le due classi dati rispettando esattamente i nomi e i tipi degli attributi del diagramma UML, includendo la conversione `Double.parseDouble(lunghezza_km)` per i calcoli fisici.

2. **Fase 2 — Caricamento Dati (`tracciati.json`, `auto.json` e API):** Creare i file JSON nella cartella `resources` del progetto e implementare il caricamento tramite Gson/Jackson, integrando opzionalmente la chiamata HTTP a TheSportsDB tramite `idTeam` e `idVenue`.

3. **Fase 3 — Sviluppo della GUI (`GuiWEC.java`):** Realizzare la finestra grafica in Java Swing/JavaFX con i selettori per il tracciato e le auto, il campo per inserire `nGiri` e la tabella/console per visualizzare lo `stato` e i risultati della simulazione.