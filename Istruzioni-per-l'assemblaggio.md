Delle due breadboard che avete a disposizione, la prima verrà usata interamente per lo schermo LCD, mentre la seconda conterrà i 4 led, il bottone e il piezo.

Prendete l'Arduino UNO slave e la prima breadboard, inserite il vostro schermo LCD nella stessa, e connettete i 16 pin (da sinistra verso destra) nella seguente maniera:
* LCD VSS pin a GND
* LCD VDD pin a 5V
* LCD V0 al pin di output del potenziometro, dove i due pin di input dello stesso sono collegati uno a GND e l'altro a 5V
* LCD RS pin al digital pin 12 dell'Arduino UNO
* LCD R/W pin a GND
* LCD Enable pin al digital pin 11 dell'Arduino UNO
* LCD DB0 pin a nulla
* LCD DB1 pin a nulla
* LCD DB2 pin a nulla
* LCD DB3 pin a nulla
* LCD DB4 pin al digital pin 5 dell'Arduino UNO
* LCD DB5 pin al digital pin 4 dell'Arduino UNO
* LCD DB6 pin al digital pin 3 dell'Arduino UNO
* LCD DB7 pin al digital pin 2 dell'Arduino UNO
* LCD LED+ a 5V attraverso una resistenza di 220 ohm
* LCD LED- to GND 

Se avete dubbi fate riferimento alla seguente immagine.

![](https://github.com/Matteo04x/Progetto-Architetture-Mandorlini-Spiga/blob/main/Images/Circuito%20LCD.png)  

  
Collegato l'Arduino slave allo schermo LCD, dovremo ora connetterlo all'Arduino master, in modo che possa stampare i messaggi inviategli.  
Poiché per la connessione viene utilizzata la libreria 'Wire.h', e nel progetto vengono utilizzati un Arduino UNO e un Arduino MKR WiFi 1010, dovrete connettere i pin GND, A4 e A5 dell'Arduino UNO ai rispettivi pin GND, 11 e 12 dell'Arduino MKR WiFi 1010. Nel caso utilizzaste schede diverse fate riferimento alla seguente [pagina](https://www.arduino.cc/reference/en/language/functions/communication/wire/).

Prendete ora la seconda breadboard, i 4 LED di colori diversi e le 4 resistenze da 200 ohm e connettete ognuno come in figura, ossia il catodo (la gamba più corta) a massa, connettete poi l'anodo di ogni LED al seguente pin dell'Arduino MKR WiFi 1010:
* LED verde al digital pin 7
* LED giallo al digital pin 6
* LED rosso al digital pin 5 
* LED blu al digital pin 4

Tra l'anodo dei LED e i digital pin a cui sono collegati inserite per ognuno una resistenza da 220 ohm.

![](https://github.com/Matteo04x/Progetto-Architetture-Mandorlini-Spiga/blob/main/Images/Circuito%20LED.png)

Sempre sulla seconda breadboard dovremo poi inserire un bottone, che verrà utilizzato per inviare il comando al Raspberry Pi di scattare una foto.  
Dunque prendete la resistenza da 10K ohm e il bottone, quest'ultimo è dotato di 4 pin, collegate un pin a 5V e sullo stesso lato orizzontale del bottone collegate l'altro pin a GND e nel mezzo inserite la resistenza da 10K ohm, collegate poi il pin opposto verticalmente al pin collegato a massa, al digital pin 8 dell'Arduino MKR WiFi 1010. Di seguito un'immagine da cui prendere spunto.

![](https://github.com/Matteo04x/Progetto-Architetture-Mandorlini-Spiga/blob/main/Images/Circuito%20Bottone.png)

Infine è rimasto da collegare il piezo in modo da poter riprodurre una melodia quando viene riconosciuto un utente autorizzato o meno.  
Prendete il piezo e l'ultima resistenza da 220 ohm rimasta e collegate uno dei due pin del piezo a massa, il pin rimanente al digital pin 13 dell'Arduino MKR WiFi 1010 e tra i due pin inserite la resistenza. Di seguito un'immagine da cui trarre ispirazione.

![](https://github.com/Matteo04x/Progetto-Architetture-Mandorlini-Spiga/blob/main/Images/Circuito%20Piezo.png)

Se avete seguito tutti i passaggi precedenti correttamente, il vostro circuito dovrebbe essere simile a quello presente in figura:  
![](https://github.com/Matteo04x/Progetto-Architetture-Mandorlini-Spiga/blob/main/Images/Circuito%20completo.jpeg)