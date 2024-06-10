## MQTT Broker

Aprite una nuova finestra del terminale sul Raspberry Pi

![](https://github.com/Matteo04x/Progetto-Architetture-Mandorlini-Spiga/blob/main/Images/Terminale%20Raspberry%20Pi.webp)

Eseguite il seguente comando per aggiornare il sistema:

    sudo apt update && sudo apt upgrade

Premete poi Y e Enter, e aspettate la fine dell'aggiornamento.

Per installare il Mosquitto Broker inserite questo comando nel terminale:

    sudo apt install -y mosquitto mosquitto-clients

Per fare in modo che Mosquitto si avvii automaticamente quando il Raspberry Pi si accende, è necessario eseguire il seguente comando:

    sudo systemctl enable mosquitto.service

Ora, testate l'installazione eseguendo il seguente comando:

    mosquitto -v

Questo comando restituisce la versione di Mosquitto attualmente in esecuzione sul tuo Raspberry Pi, sarà la versione 2.0.11 o superiore.

***

Eseguite poi il seguente comando, sostituendo YOUR_USERNAME con il nome utente che volete utilizzare:

    sudo mosquitto_passwd -c /etc/mosquitto/passwd YOUR_USERNAME

Nel nostro caso abbiamo utilizzato l'utente MQTT Mandorlini-Spiga, eseguite il comando come segue:

    sudo mosquitto_passwd -c /etc/mosquitto/passwd Mandorlini-Spiga

Quando eseguite il comando precedente con il nome utente desiderato, vi verrà chiesto di inserire una password. Nessun carattere verrà visualizzato mentre inserite la password. Inserite la password e memorizzate la combinazione utente/password, vi servirà nei vostri progetti per effettuare la connessione con il broker.

Il comando precedente crea un file di password chiamato passwd nella directory /etc/mosquitto.

Ora, dobbiamo modificare il file di configurazione di Mosquitto in modo che consenta solo l'autenticazione con il nome utente e la password che abbiamo definito.

Eseguite il seguente comando per modificare il file di configurazione:

    sudo nano /etc/mosquitto/mosquitto.conf

Aggiungete la seguente riga in cima al file (assicuratevi che sia in cima al file, altrimenti non funzionerà):

    per_listener_settings true

Aggiungete le seguenti tre righe per consentire la connessione agli utenti autenticati e dire a Mosquitto dove si trova il file username/password:

    allow_anonymous false
    listener 1883
    password_file /etc/mosquitto/passwd

![](https://github.com/Matteo04x/Progetto-Architetture-Mandorlini-Spiga/blob/main/Images/MQTT%20Broker%20configuration%20file.webp)

Premete CTRL-X, poi Y, e infine premete Enter per uscire e salvare le modifiche.

Riavviate Mosquitto affinché le modifiche abbiano effetto.

    sudo systemctl restart mosquitto

Per verificare se Mosquitto è effettivamente in esecuzione, potete eseguire il seguente comando:

    sudo systemctl status mosquitto

Ora avete l'autenticazione con nome utente e password abilitata. Ricordate che ogni volta che vorrete comunicare con il broker, dovrete fornire il nome utente e la password.

Per utilizzare il broker Mosquitto con le schede Arduino, dovrete conoscere l'indirizzo IP del vostro Raspberry Pi. Per recuperare l'indirizzo IP del vostro Raspberry Pi, digitate il seguente comando nella finestra del terminale del vostro Pi:

    hostname -I

![](https://github.com/Matteo04x/Progetto-Architetture-Mandorlini-Spiga/blob/main/Images/Raspberry%20Pi%20ip.webp)

***
## Arduino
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
Aprite il file Master.ino, contenuto nella cartella Master, nell'Arduino IDE e modificate i parametri contenuti nel file 'secrets.h', inserendo il nome e la password della vostra rete wifi rispettivamente nelle macro WIFI_SSID e WIFI_PASSWORD. Inoltre, nel caso aveste utilizzato un nome utente o una password diversa per il broker MQTT dovrete modificare anche le macro relative allo stesso, altrimenti il vostro Arduino non sarà in grado di connettersi al broker, e di conseguenza non potrà utilizzare il protocollo MQTT. Nella macro MQTT_BROKER_IP dovrete poi inserire l'indirizzo ip restituito dal comando **hostname - I** eseguito in precedenza sul Raspberry Pi.

    #define WIFI_SSID "" // Inserire il nome della rete WiFi tra le virgolette
    #define WIFI_PASSWORD "" // Inserire la password della rete WiFi tra le virgolette

    #define MQTT_BROKER_IP "192.168.1.144"
    #define MQTT_BROKER_PORT 1883
    #define MQTT_BROKER_USERNAME "Mandorlini-Spiga" //Inserire il nome utente del broker se diverso
    #define MQTT_BROKER_PASSWORD "password" //Inserire la password del broker se diversa
    #define MQTT_CLIENT_ID "Arduino"

Collegate l'Arduino MKR WiFi 1010 al vostro pc e caricate il file Master.ino sulla scheda attraverso l'Arduino IDE.

Faremo ora la stessa cosa ma per lo slave, quindi aprite il file Slave.ino, contenuto nella cartella Slave, sull'Arduino IDE, collegate poi l'Arduino UNO al vostro pc e caricate il codice. 