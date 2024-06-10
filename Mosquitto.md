MQTT è un acronimo che sta per Message Queuing Telemetry Transport. MQTT è un protocollo di messaggistica semplice, progettato per dispositivi con risorse limitate e larghezza di banda ridotta. Quindi, è la soluzione perfetta per scambiare dati tra più dispositivi IoT.

La comunicazione MQTT funziona come un sistema di pubblicazione e sottoscrizione. I dispositivi pubblicano messaggi su un argomento specifico. Tutti i dispositivi che sono sottoscritti a quell'argomento ricevono il messaggio.

Il broker MQTT è responsabile della ricezione di tutti i messaggi, del filtraggio dei messaggi, della decisione su chi è interessato a essi e poi della pubblicazione del messaggio a tutti i client sottoscritti.

![](https://github.com/Matteo04x/Progetto-Architetture-Mandorlini-Spiga/blob/main/Images/MQTT%20Broker.webp)

Vi sono diversi broker che potete utilizzare, nel nostro progetto noi utilizzeremo il Mosquitto Broker installato su un Raspberry Pi.

Potete anche installare il broker Mosquitto sul un PC (che non è conveniente come usare una scheda Raspberry Pi, perché dovreste tenere il vostro computer acceso tutto il tempo per mantenere attiva la connessione MQTT tra i vostri dispositivi).