Uso dell'AI
Ho usato l'AI per impostare CSS (font Bricolage Grotesque, menu responsive, header sticky), completare i JSON e dati/SCHEMA.md con schema Mermaid, scrivere il fetch per eventi/sedi e per Open-Meteo, e guidare test ed errori.

Problematiche e soluzioni
Blocco fetch su file://: risolto usando un server locale e aggiungendo un fallback dati in JS per l'apertura diretta da disco.

Mancata visualizzazione sul sito pubblico: verificati percorsi, maiuscole/minuscole, sintassi JSON e pubblicazione della cartella dati/.

Posizione sezione meteo in info.html: spostata sotto mappa e indirizzi, come previsto.

Dettagli di coerenza: allineato sede_id nei JSON/schema e corretto il refuso del selettore universale nel CSS.


uso dell'AI - consegna 9 
Preparazione e conversione dei dati: hai usato l'AI per tradurre i dati JSON nei file dati/eventi.csv e dati/sedi.csv verificando numero di record e intestazioni, così da concentrarti sulla struttura del foglio Google e sull'importazione corretta (evitando la conversione automatica di date e orari).

Integrazione mirata del codice (programma.html): hai chiesto interventi mirati sul tuo HTML esistente anziché file sostituiti alla cieca, usando l'AI per introdurre Papa Parse da CDN, leggere gli URL CSV pubblicati con fetch e normalizzare come stringhe id e sede_id.

Chiarimenti concettuali e sintattici: hai sfruttato il dialogo per sciogliere dubbi pratici (uso delle virgolette per gli URL in JavaScript, pagina esatta in cui inserire i link del foglio) e per comprendere il funzionamento della formula CHOOSECOLS(IMPORTFEED(...)) con cui Google Fogli aggira i blocchi CORS del browser sui feed RSS esterni.
