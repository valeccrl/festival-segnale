Uso dell'AI
Ho usato l'AI per impostare CSS (font Bricolage Grotesque, menu responsive, header sticky), completare i JSON e dati/SCHEMA.md con schema Mermaid, scrivere il fetch per eventi/sedi e per Open-Meteo, e guidare test ed errori.

Problematiche e soluzioni
Blocco fetch su file://: risolto usando un server locale e aggiungendo un fallback dati in JS per l'apertura diretta da disco.

Mancata visualizzazione sul sito pubblico: verificati percorsi, maiuscole/minuscole, sintassi JSON e pubblicazione della cartella dati/.

Posizione sezione meteo in info.html: spostata sotto mappa e indirizzi, come previsto.

Dettagli di coerenza: allineato sede_id nei JSON/schema e corretto il refuso del selettore universale nel CSS.