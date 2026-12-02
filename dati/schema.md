# Scheda dati — Segnale

## 1. Entità

Il progetto utilizza due entità:
- *Evento*: rappresenta un appuntamento del festival.
- *Sede*: rappresenta un luogo in cui si svolgono gli eventi.

## 2. Campi

Nel CSV tutti i valori arrivano come testo (e in JavaScript `id` e `sede_id` vengono normalizzati come stringhe per il collegamento tra le entità).

### Evento (scheda `eventi` pubblicata in CSV; `dati/eventi.csv` e `dati/eventi.json` come copia)

| Campo | Tipo | Esempio |
|---|---|---|
| id | Testo (identificativo) | "1" |
| titolo | Stringa | "Lettere in movimento" |
| data | Data (YYYY-MM-DD) | "2026-06-12" |
| orario | Stringa (HH:MM) | "10:00" |
| categoria | Stringa | "Incontro" |
| descrizione | Stringa | "Un incontro su tipografia..." |
| immagine | Stringa | "assets/lettere-in-movimento.svg" |
| immagine_alt | Stringa | "Lettere geometriche disposte su una griglia" |
| sede_id | Testo (chiave esterna) | "1" |

### Sede (scheda `sedi` pubblicata in CSV; `dati/sedi.csv` e `dati/sedi.json` come copia)

| Campo | Tipo | Esempio |
|---|---|---|
| id | Testo (identificativo) | "1" |
| nome | Stringa | "Officina Nord — Sede centrale" |
| indirizzo | Stringa | "Torino" |

## 3. Chiavi primarie

Entrambe le entità hanno una chiave primaria `id` univoca all'interno della rispettiva scheda e stabile nel tempo (letta come stringa dal CSV e normalizzata nello script).

## 4. Relazione tra le entità

Una sede può ospitare più eventi, mentre ogni evento si svolge in una sola sede.

Il campo `Evento.sede_id` è una chiave esterna che fa riferimento a `Sede.id`.

## 5. Quantità dei dati

- *Eventi:* 6
- *Sedi:* 3

## 6. Aggiornamento dei dati

I dati vengono aggiornati direttamente nelle schede `eventi` e `sedi` del foglio Google pubblicato sul web (in formato CSV). Chi aggiorna i contenuti interviene sul foglio senza modificare il codice e senza fare commit nella repository: la pagina legge i dati aggiornati dagli indirizzi CSV pubblicati (con Papa Parse). I file in `dati/` restano come copia/riferimento locale.

## 7. Che cosa mostra la pagina

La pagina Programma legge eventi e sedi dai due indirizzi CSV pubblicati tramite Papa Parse e mostra le schede dei sei eventi, con titolo, data, orario, categoria, descrizione e immagine. Ogni evento è collegato alla propria sede tramite `sede_id` (normalizzato a stringa), così da visualizzarne il nome recuperato dalle sedi (oppure `"Sede da definire"` se non trovata).

La pagina Info e luoghi presenta le sedi del festival, con i relativi indirizzi, la galleria e la mappa.

## 8. Schema della relazione Evento–Sede

```mermaid
erDiagram
    SEDE ||--o{ EVENTO : ospita
    SEDE {
        string id PK
        string nome
        string indirizzo
    }
    EVENTO {
        string id PK
        string titolo
        date data
        string orario
        string categoria
        string descrizione
        string immagine
        string immagine_alt
        string sede_id FK
    }