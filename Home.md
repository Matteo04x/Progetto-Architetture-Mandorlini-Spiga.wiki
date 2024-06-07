Benvenuti alla wiki del Progetto di Architetture dei Calcolatori e Cloud Computing del gruppo Mandorlini-Spiga!

Il nostro progetto sfrutta il servizio di Amazon chiamto Rekognition per il riconoscimento di ciò che viene trovato nelle foto scattate. Questo servizio analizza le immagini e restituisce una descrizione di ciò che contengono, valutata con un grado di confidenza. Tuttavia, l'obiettivo del progetto va oltre il semplice riconoscimento di immagini: se viene individuata una persona, si avvia una procedura particolare che dipende dai permessi assegnati a tale persona.

Iniziamo con l'hardware: abbiamo due Arduino e un Raspberry Pi. Il Raspberry Pi svolge un ruolo centrale, fungendo sia da broker MQTT che da client. L'Arduino, invece, agisce come client MQTT. Ma che cos'è MQTT? MQTT, anche detto mosquitto, è un protocollo leggero di messaggistica utilizzato per la comunicazione tra dispositivi IoT. 

Quando un utente preme un bottone collegato a uno degli Arduino, questo invia un messaggio alla sua newsletter MQTT tramite il broker MQTT, che è il nostro Raspberry Pi.

Una volta ricevuto il messaggio, il Raspberry Pi agisce di conseguenza. Innanzitutto, scatta una foto utilizzando una webcam USB collegata ad esso. La foto viene poi inviata a un servizio di riconoscimento immagini di Amazon. Questo servizio, analizza l'immagine e restituisce una descrizione di ciò che contiene, valutata con un grado di confidenza.

Il Raspberry Pi controlla quindi se nella descrizione è stata individuata una persona. Se sì, invia la foto ad un altro servizio Amazon che la memorizza e poi esegue un'ulteriore verifica attraverso Amazon Rekognition per determinare se l'utente è autorizzato o meno.

Una volta ottenuta la risposta, il Raspberry Pi pubblica il risultato sulla sua newsletter MQTT. A questo punto, l'Arduino è pronto a leggere il messaggio pubblicato dal Raspberry Pi sulla newsletter.

Se l'Arduino rileva che l'utente è autorizzato, attiva un LED blu e suona una melodia specifica per indicare l'accesso consentito. Tuttavia, se l'autorizzazione viene negata, l'Arduino reagisce in modo diverso: accende un LED rosso e suona una melodia diversa per segnalare che l'accesso è stato respinto. In alternativa, se non viene rilevata nessuna persona nell'immagine, l'Arduino si comporta normalmente senza attivare il LED o suonare la melodia, ma stampando i 10 oggetti col grado di confidenza più alto riconosciuti dal servizio nell'immagine scattata.

Inoltre, l'Arduino che funge da client WiFi controlla due LED: uno verde che indica la sua disponibilità per nuove richieste e uno giallo che si accende quando il bottone viene premuto e rimane acceso fino a quando l'altro Arduino, funzionante come slave, ha completato il suo compito di stampa.

