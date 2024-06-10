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

Quando eseguite il comando precedente con il nome utente desiderato, vi verrà chiesto di inserire una password (la password da noi utilizzata è stata password). Nessun carattere verrà visualizzato mentre inserite la password. Inserite la password e memorizzate la combinazione utente/password, vi servirà nei vostri progetti per effettuare la connessione con il broker.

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