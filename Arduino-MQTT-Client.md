Prima di caricare il codice sulle due schede Arduino dovrete installare alcune librerie sull'IDE di Arduino. Seguite i seguenti passaggi:
1. aprite Arduino IDE
2. dirigetevi sulla barra laterale a sinistra
3. cliccate sull'icona dei libri affiancati, si aprirà il library manager
4. ricercate nella barra di ricerca la libreria PubSubClient di Nick O'Leary e poi la libreria WiFiNINA di Arduino e installatele entrambe

La prima libreria che avete installato serve per far sì che l'Arduino possa utilizzare il protocollo MQTT, la seconda libreria è necessaria affinché l'Arduino possa connettersi alla rete wifi.

Inoltre dovrete installare un'ulteriore libreria importandola direttamente nell'Arduino IDE, per far sì che la melodia venga riprodotta correttamente. I passi da seguire sono i seguenti:
1. scaricate la libreria pitches.zip dalla sezione Code di questo progetto
2. aprite Arduino IDE 
3. cliccate su Sketch in alto a sinistra
4. cliccate poi su Include Library
5. cliccate poi su Add .ZIP library e selezionate la libreria pitches.zip

Fatto ciò, scaricate la cartella Master e la cartella Slave dalla pagina code di questo progetto.

Aprite il file Master.ino, contenuto nella cartella Master, nell'Arduino IDE e come fatto in precedenza per il Raspberry Pi MQTT client anche per l'Arduino MQTT client dovrete modificate i parametri contenuti nel file 'secrets.h', inserendo il nome e la password della vostra rete wifi rispettivamente nelle macro WIFI_SSID e WIFI_PASSWORD. Inoltre, nel caso aveste utilizzato un nome utente o una password diversa per il broker MQTT dovrete modificare anche le macro relative allo stesso, altrimenti il vostro Arduino non sarà in grado di connettersi al broker, e di conseguenza non potrà utilizzare il protocollo MQTT. Nella macro MQTT_BROKER_IP dovrete poi inserire l'indirizzo ip restituito dal comando **hostname - I** eseguito in precedenza sul Raspberry Pi.

    #define WIFI_SSID "" // Inserire il nome della rete WiFi tra le virgolette
    #define WIFI_PASSWORD "" // Inserire la password della rete WiFi tra le virgolette

    #define MQTT_BROKER_IP "192.168.1.144"
    #define MQTT_BROKER_PORT 1883
    #define MQTT_BROKER_USERNAME "Mandorlini-Spiga" //Inserire il nome utente del broker se diverso
    #define MQTT_BROKER_PASSWORD "password" //Inserire la password del broker se diversa
    #define MQTT_CLIENT_ID "Arduino"

Collegate l'Arduino MKR WiFi 1010 al vostro pc e caricate il file Master.ino sulla scheda attraverso l'Arduino IDE.

Fate ora la stessa cosa ma per lo slave, quindi aprite il file Slave.ino, contenuto nella cartella Slave, sull'Arduino IDE, collegate poi l'Arduino UNO al vostro pc e caricate il codice. 