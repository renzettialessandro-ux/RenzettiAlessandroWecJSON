# Documentazione Tecnica: Simulatore di Gara WEC

## 1. Obiettivi del Progetto

L'obiettivo del progetto è realizzare un'applicazione dotata di **interfaccia grafica che permetta all'utente di configurare e simulare una gara automobilistica basata sul campionato **FIA World Endurance Championship (WEC)**.

### Funzionalità principali

1. **Selezione del Tracciato:** L'utente può scegliere uno dei circuiti ufficiali del calendario WEC, visualizzandone informazioni tecniche (lunghezza, numero di curve, paese) e immagini recuperate dinamicamente.
2. **Gestione della Griglia di Partenza (Auto):** L'utente può selezionare e aggiungere in griglia vetture appartenenti alle categorie **Hypercar** e **LMGT3**, visualizzando scuderia, modello, specifiche tecniche e livrea.
3. **Simulazione della Corsa:** Un motore di simulazione calcola l'andamento della gara giro dopo giro in base alle caratteristiche del tracciato (es. lunghezza, rettilinei vs curve) e alle prestazioni delle auto selezionate (potenza, classe, gestione gomme/carburante), aggiornando la classifica in tempo reale sull'interfaccia grafica.

---

## 2. Architettura del Sistema (Strategia Ibrida)

A causa dei limiti del piano gratuito di **TheSportsDB** (chiave `123`, che limita i risultati ad alcune chiamate e non fornisce telemetria o schede tecniche dettagliate delle vetture), il progetto adotta un'**architettura ibrida**:

* **Dati Dinamici (API TheSportsDB):** Utilizzati per scaricare loghi dei team, fotografie reali delle auto (`Fanart`), descrizioni e informazioni generali sui circuiti (`Venues`).
* **Dati Statici/Fisici (File JSON Locali):** Due file (`tracciati_wec.json` e `auto_wec.json`) contengono i parametri tecnici necessari al motore di simulazione (lunghezza circuito, curve, velocità massima, accelerazione, consumo) collegati ai dati online tramite `idTeam` e `idVenue`.

---

## 3. Specifiche delle API WEC (TheSportsDB)

* **Base URL:** `https://www.thesportsdb.com/api/v1/json/123/`
* **ID Lega WEC:** `4413`
* **Formato risposta:** `JSON`

### 3.1 Endpoint per Scuderie e Vetture

| Scopo                               | Endpoint               | Parametri      |
|:----------------------------------- |:---------------------- |:-------------- |
| Elenco scuderie WEC                 | `lookup_all_teams.php` | `?id=4413`     |
| Dettagli e foto (`Fanart`) scuderia | `lookupteam.php`       | `?id={idTeam}` |
| Immagine livrea/auto (`Equipment`)  | `lookupequipment.php`  | `?id={idTeam}` |

#### Campi JSON rilevanti (`teams`)

```json
{
  "idTeam": "137217",
  "strTeam": "Toyota Gazoo Racing WEC",
  "strBadge": "https://.../badge.png",
  "strFanart1": "https://.../auto_in_pista.jpg",
  "strDescriptionEN": "Descrizione della scuderia e della vettura..."
}
```

### 3.2 Endpoint per Tracciati (`Venues`)

| Scopo                        | Endpoint           | Parametri           |
|:---------------------------- |:------------------ |:------------------- |
| Dettagli circuito tramite ID | `lookupvenue.php`  | `?id={idVenue}`     |
| Ricerca circuito per nome    | `searchvenues.php` | `?v={nomeCircuito}` |

#### Campi JSON rilevanti (`venues`)

```json
{
  "idVenue": "27575",
  "strVenue": "Monza Circuit",
  "strCountry": "Italy",
  "strThumb": "https://.../circuito.jpg",
  "strMap": "https://.../mappa_tracciato.png"
}
```

### 3.3 Endpoint per Calendario ed Eventi

| Scopo                  | Endpoint                          | Note                                                                                      |
|:---------------------- |:--------------------------------- |:----------------------------------------------------------------------------------------- |
| Sessioni stagione 2026 | `eventsseason.php?id=4413&s=2026` | *Limite piano gratuito: restituisce max 15 sessioni (include prove libere e qualifiche).* |
| Prossimi eventi WEC    | `eventsnextleague.php?id=4413`    | Utile per mostrare il prossimo weekend di gara nella home.                                |

---

## 4. Progettazione delle Classi (Diagramma e Struttura OOP)

Il cuore del software è strutturato secondo il paradigma della programmazione orientata agli oggetti (OOP). Di seguito sono definite le 4 classi principali (implementabili in Python, Java, C# o TypeScript/JavaScript).

### Diagramma delle Relazioni

```
+-------------------+          +-------------------+
|     Tracciato     |          |       Auto        |
+-------------------+          +-------------------+
| - idVenue         |          | - idTeam          |
| - nome            |          | - modello         |
| - paese           |          | - scuderia        |
| - lunghezzaKm     |          | - classe          |
| - numeroCurve     |          | - velocitaMax     |
| - urlImmagine     |          | - accelerazione   |
+-------------------+          | - affidabilita    |
          ^                    | - urlFoto         |
          |                    +-------------------+
          |                              ^
          | 1                            | 1..*
          +--------------+---------------+
                         |
                 +-------+-------+
                 |  Simulazione  |
                 +---------------+
                 | - tracciato   |
                 | - grigliaAuto |
                 | - giriTotali  |
                 | - giroAttuale |
                 +---------------+
                         |
                         | 1..*
                         v
                 +---------------+
                 | StatoVettura  |
                 +---------------+
                 | - auto        |
                 | - tempoTotale |
                 | - giroVeloce  |
                 | - usuraGomme  |
                 | - carburante  |
                 | - posizione   |
                 +---------------+
```

### Dettaglio delle Classi

#### 1. Classe `Tracciato`

Rappresenta il circuito selezionato dall'utente.

* **Attributi:**
  * `idVenue` (String): ID su TheSportsDB.
  * `nome` (String): Nome ufficiale del circuito (es. *Circuit de la Sarthe*).
  * `paese` (String): Nazione ospitante.
  * `lunghezzaKm` (Float): Lunghezza di un singolo giro in chilometri.
  * `numeroCurve` (Int): Numero di curve (usato per calcolare l'importanza dell'aerodinamica rispetto alla velocità pura).
  * `urlMappa` (String): URL dell'immagine della mappa o foto dal JSON/API.
* **Metodi:**
  * `calcolaTempoBaseGiro(classeAuto)`: Restituisce il tempo medio di percorrenza in secondi in base alla lunghezza del tracciato e alla categoria dell'auto (Hypercar vs LMGT3).

#### 2. Classe `Auto`

Rappresenta il modello di vettura iscrivibile alla gara.

* **Attributi:**
  * `idTeam` (String): ID scuderia su TheSportsDB.
  * `modello` (String): Nome dell'auto (es. *Ferrari 499P*, *Toyota GR010 Hybrid*).
  * `scuderia` (String): Nome del team.
  * `classe` (String): `"Hypercar"` oppure `"LMGT3"`.
  * `velocitaMax` (Int): Valore statistico (1-100) per i tratti veloci.
  * `maneggevolezza` (Int): Valore statistico (1-100) per le curve.
  * `affidabilita` (Int): Probabilità (1-100) di non subire guasti o penalità.
  * `urlFoto` (String): URL immagine (`strFanart1` o `strBadge` da TheSportsDB).
* **Metodi:**
  * `calcolaPrestazioneSulTracciato(tracciato)`: Combina `velocitaMax` e `maneggevolezza` pesandoli in base al rapporto tra lunghezza e numero di curve del tracciato.

#### 3. Classe `StatoVettura` (Partecipante in gara)

Collega un'istanza di `Auto` ai suoi dati dinamici durante la corsa (permette anche di schierare due auto uguali con numeri diversi).

* **Attributi:**
  * `numeroGara` (Int): Numero identificativo sulla livrea (es. `#50`, `#51`, `#8`).
  * `auto` (Auto): Riferimento all'oggetto `Auto`.
  * `tempoTotaleSec` (Float): Tempo accumulato dall'inizio della gara.
  * `ultimoGiroSec` (Float): Tempo dell'ultimo giro completato.
  * `migliorGiroSec` (Float): Record personale in gara.
  * `usuraGomme` (Float): Percentuale da `100.0` (nuove) a `0.0` (usurate).
  * `carburante` (Float): Percentuale serbatoio da `100.0` a `0.0`.
  * `aiBox` (Boolean): Indica se l'auto sta effettuando un pit-stop nel giro corrente.
* **Metodi:**
  * `aggiornaGiro(tempoGiro)`: Aggiunge il tempo, aggiorna il miglior giro e riduce carburante e usura gomme.
  * `effettuaPitStop()`: Ripristina gomme e carburante al 100%, aggiungendo una penalità di tempo fissa (es. +25 secondi) al giro.

#### 4. Classe `Simulazione`

Gestisce la logica della corsa, il cronometro e l'ordinamento della classifica.

* **Attributi:**
  * `tracciato` (Tracciato): Il circuito scelto.
  * `partecipanti` (Lista di `StatoVettura`): Le auto schierate in griglia.
  * `giriTotali` (Int): Durata della gara in giri.
  * `giroCorrente` (Int): Contatore del giro in corso.
  * `inCorso` (Boolean): Stato della simulazione.
* **Metodi:**
  * `aggiungiAuto(auto, numeroGara)`: Inserisce una nuova vettura nella griglia di partenza.
  * `rimuoviAuto(numeroGara)`: Rimuove una vettura prima della partenza.
  * `simulaProssimoGiro()`: Calcola il tempo sul giro per ogni partecipante (aggiungendo una piccola variabile casuale per i sorpassi/traffico), gestisce i pit-stop automatici quando il carburante scende sotto il 15% e aggiorna la classifica.
  * `getClassificaGenerale()`: Restituisce i partecipanti ordinati per `tempoTotaleSec` crescente.
  * `getClassificaPerClasse(classe)`: Filtra e ordina separatamente **Hypercar** e **LMGT3**.

---

## 5. Piano di Sviluppo del Progetto (Fasi Operative)

Per realizzare l'applicazione in modo ordinato e modulare, si consiglia di procedere in 4 fasi:

### Fase 1: Preparazione dei Dati (JSON + API Client)

1. Creare i file `tracciati_wec.json` e `auto_wec.json` con i parametri tecnici delle vetture e dei circuiti.
2. Scrivere un modulo `ApiService` che interroga gli endpoint `lookupteam.php` e `lookupvenue.php` di TheSportsDB all'avvio dell'app per scaricare le immagini aggiornate, salvandole in memoria (cache) per evitare chiamate ripetute.

### Fase 2: Sviluppo del Motore di Simulazione

1. Implementare le 4 classi (`Tracciato`, `Auto`, `StatoVettura`, `Simulazione`) senza alcuna dipendenza dall'interfaccia grafica.
2. Testare la logica tramite console/terminale verificando che una gara di 10 giri produca distacchi realistici tra Hypercar e LMGT3 e gestisca correttamente i pit-stop.

### Fase 3: Realizzazione dell'Interfaccia Grafica (GUI)

Dividere la schermata principale in **3 pannelli**:

1. **Pannello Configurazione Circuito:** Menu a tendina per selezionare il tracciato, anteprima della mappa/foto e slider per impostare il numero di giri della gara.
2. **Pannello Garage / Griglia:** Elenco delle auto disponibili (filtrabili per Hypercar / LMGT3) con foto, scheda sintetica e pulsante *"Aggiungi in griglia"*.