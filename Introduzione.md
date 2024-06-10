Il nostro progetto utilizza l'API DetectLabels di Amazon Rekognition di AWS per analizzare immagini e identificare etichette comuni nelle foto. L'analisi fornisce un elenco di etichette con descrizioni e punteggi di confidenza, che indicano la probabilità di accuratezza di ciascuna etichetta. Tuttavia, l'obiettivo del progetto va oltre il semplice riconoscimento di immagini: se viene individuata una persona, si avvia una procedura particolare che dipende dai permessi assegnati a tale persona.

Il nostro progetto utilizza un protocollo leggero di messaggistica per la comunicazione tra dispositivi IoT, chiamato mosquitto o MQTT. 
Iniziamo con l'hardware: abbiamo due Arduino, uno con scheda WiFi integrata e l'altro senza, e un Raspberry Pi. Il Raspberry Pi svolge un ruolo centrale, fungendo sia da broker MQTT che da client. L'Arduino, invece, agisce solo come client MQTT. 

L'Arduino con la scheda WiFi integrata, si comporta come un master nei confronti del secondo Arduino, che agisce come slave, il cui unico compito è quello di stampare i messaggi inviatigli dal master sullo schermo LCD a cui è collegato.

Quando un utente preme un bottone collegato all'Arduino master, questo pubblica un messaggio sulla sua 'newsletter' MQTT tramite il broker MQTT, che è il nostro Raspberry Pi.

Una volta ricevuto il comando, il Raspberry Pi scatta una foto utilizzando una webcam USB collegata allo stesso. La foto viene poi inviata ad una lambda function che, mediante una richiesta HTTP POST, comunica con il servizio di riconoscimento immagini di Amazon che analizza l'immagine e restituisce una descrizione di ciò che contiene, valutata con un grado di confidenza.

Il Raspberry Pi controlla quindi se nella descrizione è stata individuata una persona. Se sì, avvengono due richieste HTTP: la prima per salvare l'immagine sull'apposito bucket e la seconda per inviare la foto all'altra lambda function che, a sua volta, comunica con l'API di riconoscimento immagini di Amazon Rekognition per determinare se l'utente sia autorizzato o meno, cioè, determina se la sua foto è presente tra quelle contenute nel bucket o no.

Una volta ottenuta la risposta, il Raspberry Pi pubblica il risultato sulla sua newsletter MQTT.

L'Arduino legge il risultato dell'elaborazione, pubblicato dal Raspberry, e se rileva che l'utente è autorizzato, attiva un LED blu e suona una melodia specifica per indicare l'accesso consentito. Invece, se l'autorizzazione viene negata, l'Arduino accende un LED rosso e suona una melodia diversa per segnalare che l'accesso è stato respinto. Dopo aver finito di riprodurre la melodia l'Arduino stamperà i 9 oggetti individuati dal servizio con il loro grado di confidenza.

In alternativa, se non viene rilevata nessuna persona nell'immagine, l'Arduino si comporta normalmente senza attivare il LED o suonare la melodia, ma stampando i 10 oggetti col grado di confidenza più alto riconosciuti dal servizio nell'immagine scattata.

L'Arduino master controlla anche due LED: uno verde che indica la sua disponibilità per nuove richieste e uno giallo che si accende quando il bottone viene premuto e rimane acceso fino a quando l'altro Arduino, lo slave, ha completato il suo compito di stampa.