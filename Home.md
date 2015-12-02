# WeatherIM wiki

## Strumenti utilizzati:

* **OpenWeatherMap**: usato per ricavare le informazioni meteo.
* **Google Geocode**: usato per ricavare le coordinate di un indirizzo.
* **JavaSwing**: usato per creare un'interfaccia grafica basilare per mostrare i dati trovati.
* **HTTP**: usato per creare una connessione coi servizi da cui ricavare i dati.
* **XML**: formato dei dati ricavati.
* **XPath**: usato per estrarre dal file XML i dati interessati.

## Come funziona?

Tramite una connessione HTTP ci colleghiamo ai servizi di Geocoding e OpenWeather, e carichiamo i dati su un file XML.
In seguito, tramite l'utilizzo della libreria XPath, estraiamo dal file i dati di nostro interesse, come la longitudine, latitudine ecc...

## Cosa deve fare l'utente?

L'utente deve soltanto avviare il programma e inserire la località di cui vuole conoscere le informazioni.
Esse verranno stampate a video tramita l'utilizzo di una GUI basilare.

## Come è organizzato il progetto?

Sono presenti 3 package: uno per il meteo, uno per il luogo e uno per l'interfaccia grafica.
Nel primo abbiamo 3 classi, una per la creazione di un oggetto Weather, che conterrà i dati relativi al meteo; una per rendere valido l'indirizzo di OpenWeather da cui prendiamo i dati e infine quella per l'estrazione dei dati da stampare a video.
Il secondo si differenzia dal primo solo per la mancanza della classe che gestisce l'indirizzo, visto che non risulta necessaria.
Il terzo contiene un semplice Frame per mostrare i dati ricavati, più un main di prova per verificare il funzionamente dei metodi del progetto.



