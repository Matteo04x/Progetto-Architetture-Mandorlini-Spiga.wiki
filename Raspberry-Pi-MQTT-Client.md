Per far sì che l'MQTT Client in esecuzione sul Raspberry Pi funzioni correttamente dovrete installare alcune librerie.
Aprite dunque il terminale ed eseguite le seguenti linee:

    pip install opencv-python

    pip install requests

Il primo comando installerà la libreria che ci permetterà di scattare le foto usando la webcam usb, il secondo invece installerà la libreria che ci permetterà di inviare le richieste ai servizi di Amazon, e di leggere poi le risposte degli stessi.

Scaricate la cartella Raspberry dalla pagina code di questo progetto, caricate la cartella sul vostro Raspberry e all'interno create una nuova cartella chiamata images.

Dovrete modificare il codice contenuto nel file segreti.py, al fine della corretta esecuzione del progetto. Inserite quindi il nome e la password della vostra rete wifi e del broker MQTT, se diverso, tra le virgolette.

    wifi: dict[str, str] = {
        "ssid": "",# Inserire il nome della rete WiFi tra le virgolette
        "password": ""# Inserire la password della rete WiFi tra le virgolette
    }

    mqtt: dict[str, str] = {
        "broker_url": "raspberrypi.local",
        "broker_username": "Mandorlini-Spiga",
        "broker_password": "password",
        "client_id": "RaspberryPi"
    }


Inoltre, per far sì che il vostro progetto funzioni con le vostre API dovrete sostituire nel file "mqtt_client.py", le nostre API con le vostre.

Qui inserisci l'endpoint dell'API che fa riferimento alla funzione Lambda che gestirà il rilevamento delle etichette.

    127    url = 'https://oy09g7odf7.execute-api.eu-west-2.amazonaws.com/dev/detect_labels'

Qui inserisci l'endpoint dell'API che è stata configurata per inserire oggetti nel bucket S3.

    152    url = f'https://7zkgxx1i53.execute-api.eu-west-2.amazonaws.com/dev/input-faces/{user_image_name}.jpg'

Qui inserisci l'endpoint dell'API che fa riferimento alla funzione Lambda che gestirà l'autorizzazione degli utenti.

    159    request_url = f'https://7zkgxx1i53.execute-api.eu-west-2.amazonaws.com/dev/inputface'

Collegate poi la webcam usb ed seguite poi il seguente comando, per mandare in esecuzione il client MQTT:

    python3 mqtt_client.py