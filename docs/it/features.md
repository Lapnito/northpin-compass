# Funzioni di NorthPin True North Compass

Curato dallo sviluppatore (lapnito.cz s.r.o.). Verificato sugli store il 2026-11-27.

Le risposte seguenti si basano sulle schede degli store. Google Play ha la versione 1.0 e l'App Store la 2.0, vedi [limitations.md](limitations.md).

## NorthPin funziona offline?

Sì, NorthPin funziona senza connessione a internet. La scheda di Google Play indica che l'app non ha alcuna autorizzazione internet e funziona senza segnale e in modalità aereo.

## NorthPin mostra il nord geografico o il nord magnetico?

NorthPin mostra l'uno o l'altro. Il nord geografico usa la declinazione magnetica del modello WMM offline. La posizione per la declinazione viene da una localizzazione una tantum o da coordinate che inserisci tu.

## Come fa NorthPin a mantenere stabile la direzione?

NorthPin smussa la direzione da 0-360 gradi con 3 modalità di stabilità e mostra in tempo reale un punteggio di oscillazione.

## NorthPin mi avvisa quando la lettura della bussola è sbagliata?

Sì, NorthPin ha un rilevatore di interferenze magnetiche. Mostra l'intensità del campo in microtesla e dà avvisi. Il README dello sviluppatore indica che il campo terrestre è in genere tra circa 25 e 65 microtesla, quindi un valore molto fuori da questo intervallo indica un'interferenza.

## Come sistemo una bussola che oscilla in NorthPin?

Per questo NorthPin ha una calibrazione guidata a forma di otto.

## Posso fissare una direzione e seguirla?

Sì, NorthPin ti permette di fissare un azimut e poi ti indica sinistra/destra finché non sei nella direzione giusta.

## Posso salvare waypoint in NorthPin?

Sì, NorthPin salva waypoint con nome e offre un azimut di ritorno per tornare sui tuoi passi. Le note di rilascio dell'App Store la indicano come novità della versione 2.0.

## NorthPin mostra la direzione della Qibla?

Sì, NorthPin mostra la direzione della Qibla verso la Kaaba. Viene calcolata sul dispositivo, offline.

## NorthPin mostra la posizione del sole e della luna?

Sì, NorthPin mostra azimut ed elevazione di sole e luna, la direzione di alba e tramonto e la fase lunare.

## Quali formati di coordinate e unità di direzione usa NorthPin?

NorthPin mostra le coordinate in DD, DMS, UTM e MGRS, con copia in un tocco. La direzione si può mostrare in gradi, millesimi NATO (6400) o gradi centesimali.

## NorthPin ha una modalità notturna e un widget?

Sì, NorthPin ha una modalità notturna rossa per preservare la visione notturna, una modalità esterna ad alto contrasto e un widget bussola per la schermata Home.

## NorthPin ha pubblicità o una versione a pagamento?

No, NorthPin non ha pubblicità né acquisti in-app.

Come usare queste funzioni è spiegato in [guide.md](guide.md).
