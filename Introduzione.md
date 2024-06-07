Il nostro progetto sfrutta il servizio di Amazon chiamato Rekognition per il riconoscimento di ciò che viene trovato nelle foto scattate. Questo servizio analizza le immagini e restituisce una descrizione di ciò che contengono, valutata con un grado di confidenza. Tuttavia, l'obiettivo del progetto va oltre il semplice riconoscimento di immagini: se viene individuata una persona, si avvia una procedura particolare che dipende dai permessi assegnati a tale persona.

Il nostro progetto utilizza un protocollo leggero di messaggistica per la comunicazione tra dispositivi IoT, chiamato mosquitto o MQTT. 
Iniziamo con l'hardware: abbiamo due Arduino, uno con scheda WiFi integrata e l'altro senza, e un Raspberry Pi. Il Raspberry Pi svolge un ruolo centrale, fungendo sia da broker MQTT che da client. L'Arduino, invece, agisce solo come client MQTT. 

L'Arduino con la scheda WiFi integrata, si comporta come un master nei confronti del secondo Arduino, che agisce come slave, il cui unico compito è quello di stampare i messaggi inviatigli dal master sullo schermo LCD a cui è collegato.

Quando un utente preme un bottone collegato all'Arduino master, questo invia un messaggio alla sua newsletter MQTT tramite il broker MQTT, che è il nostro Raspberry Pi.

Una volta ricevuto il comando, il Raspberry Pi scatta una foto utilizzando una webcam USB collegata allo stesso. La foto viene poi inviata a un servizio di riconoscimento immagini di Amazon che analizza l'immagine e restituisce una descrizione di ciò che contiene, valutata con un grado di confidenza.

Il Raspberry Pi controlla quindi se nella descrizione è stata individuata una persona. Se sì, invia la foto ad un altro servizio Amazon che la memorizza e poi esegue un'ulteriore verifica attraverso Amazon Rekognition per determinare se l'utente sia autorizzato o meno.

Una volta ottenuta la risposta, il Raspberry Pi pubblica il risultato sulla sua newsletter MQTT.

L'Arduino legge il risultato dell'elaborazione e se rileva che l'utente è autorizzato, attiva un LED blu e suona una melodia specifica per indicare l'accesso consentito. Invece, se l'autorizzazione viene negata, l'Arduino accende un LED rosso e suona una melodia diversa per segnalare che l'accesso è stato respinto. Dopo aver finito di riprodurre la melodia l'Arduino stamperà i 9 oggetti individuati dal servizio con il loro grado di confidenza.

In alternativa, se non viene rilevata nessuna persona nell'immagine, l'Arduino si comporta normalmente senza attivare il LED o suonare la melodia, ma stampando i 10 oggetti col grado di confidenza più alto riconosciuti dal servizio nell'immagine scattata.

L'Arduino master controlla anche due LED: uno verde che indica la sua disponibilità per nuove richieste e uno giallo che si accende quando il bottone viene premuto e rimane acceso fino a quando l'altro Arduino, lo slave, ha completato il suo compito di stampa.