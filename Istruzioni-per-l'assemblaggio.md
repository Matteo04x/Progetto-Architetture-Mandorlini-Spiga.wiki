Delle due breadboard che avete a disposizione, la prima verrà usata interamente per lo schermo LCD mentre la seconda conterrà i 4 led, il bottone e il piezo.

Prendete l'Arduino slave e la prima breadboard, inserite il vostro schermo LCD nella stessa, e connettete i 16 pin (da sinistra verso destra) nella seguente maniera:
* LCD VSS pin a GND
* LCD VDD pin a 5V
* LCD V0 al pin di output del potenziometro, dove i due pin di input dello stesso sono collegati uno a GND e l'altro a 5V
* LCD RS pin al digital pin 12 dell'Arduino UNO
* LCD R/W pin a GND
* LCD Enable pin al digital pin 11 dell'Arduino UNO
* LCD DB4 pin al digital pin 5 dell'Arduino UNO
* LCD DB5 pin al digital pin 4 dell'Arduino UNO
* LCD DB6 pin al digital pin 3 dell'Arduino UNO
* LCD DB7 pin al digital pin 2 dell'Arduino UNO
* LCD LED+ a 5V attraverso una resistenza di 220 ohm
* LCD LED- to GND 

Se avete dubbi fate riferimento alla seguente immagine.

![](https://docs.arduino.cc/static/7d7b6e99f40c7e55f2e9c6175c6db5b5/260cd/LCD_Base_bb_Fritz.png)


Collegato l'Arduino slave allo schermo LCD, dovremo ora connetterlo all'Arduino master. 
Poiché per la connessione viene utilizzata la libreria 'Wire.h', e nel progetto vengono utilizzati un Arduino UNO e un Arduino MKR WiFi 1010, dovrete connettere i pin A4 e A5 dell'Arduino UNO ai rispettivi pin 11 e 12 dell'Arduino MKR WiFi 1010. Nel caso utilizzaste schede diverse fate riferimento alla seguente [pagina](https://www.arduino.cc/reference/en/language/functions/communication/wire/).