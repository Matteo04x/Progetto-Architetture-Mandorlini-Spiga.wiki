Prima di caricare il codice sulle due schede Arduino dovrete installare alcune librerie sull'IDE di Arduino. Seguite i seguenti passaggi:
* aprite Arduino IDE
* dirigetevi sulla barra laterale a sinistra
* cliccate sull'icona dei libri affiancati, si aprirà il library manager
* ricercate nella barra di ricerca la libreria PubSubClient di Nick O'Leary e poi la libreria WiFiNINA di Arduino e installatele entrambe

La prima libreria che avete installato serve per far sì che l'Arduino possa utilizzare il protocollo MQTT, la seconda libreria è necessaria affinché l'Arduino possa connettersi alla rete wifi.

Inoltre dovrete installare un'ulteriore libreria importandola direttamente nell'Arduino IDE, per far sì che la melodia venga riprodotta correttamente. I passi da seguire sono i seguenti:
* scaricate la libreria pitches.zip dalla sezione Code di questo progetto
* aprite Arduino IDE 
* cliccate su Sketch in alto a sinistra
* cliccate poi su Include Library
* cliccate poi su Add .ZIP library e selezionate la libreria pitches.zip


Fatto ciò scaricate la cartella Master e la cartella Slave dalla pagina code di questo progetto.
Aprite il file Master.ino, contenuto nella cartella Master, nell'Arduino IDE e modificate i parametri contenuti nel file 'secrets.h', inserendo il nome e la password della vostra rete wifi rispettivamente nelle macro WIFI_SSID e WIFI_PASSWORD. Inoltre, se diverse, dovrete modificare anche le macro relative al broker MQTT, altrimenti il vostro Arduino non sarà in grado di connettersi al broker, e di conseguenza non potrà utilizzare il protocollo MQTT.

Collegate l'Arduino MKR WiFi 1010 al vostro pc e caricate il file Master.ino sulla scheda attraverso l'Arduino IDE.

Faremo ora la stessa cosa ma per lo slave, quindi aprite il file Slave.ino, contenuto nella cartella Slave, sull'Arduino IDE, collegate poi l'Arduino UNO al vostro pc e caricate il codice. 