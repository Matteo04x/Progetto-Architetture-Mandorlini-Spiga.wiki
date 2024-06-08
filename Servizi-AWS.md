Iniziamo a capire come configurare i vari servizi per permettere il funzionamento del progetto. Il tutto può essere fatto comodamente dalla console fornita da AWS oppure mediante CLI. In questo mini tutorial si prenderà in considerazione l'uso della console e verranno fatti degli esempi usando le configurazioni dei servizi utilizzate per implementare la funzionalità principale del progetto.

**NOTA:** Ovviamente le seguenti operazioni richiedono che abbiate un account AWS.

### Lambda Functions

1. Accedete alla console e ricercate il servizio Lambda.
2. Dal pannello laterale selezionate "Functions" e cliccate su "Crea funzione".
3. Date e un nome alla funzione (DetectLabels) e selezionate Python 3.12 come linguaggio.
4. Nella sezione del codice copiate il codice fornito nella sezione aws della repository oppure cliccate "Carica da" e importate il file DetectLabels.py.
5. Selezionate il pannello "Configurazione" e poi dal menù a sinistra cliccate "Permessi".
6. Selezionate il "ruolo" della vostra funzione (DetectLabels-role-efu6rd2x).
7. Nella pagina in cui verrete reindirizzati (IAM) andate nella sezione Policy di autorizzazione e cliccate "Aggiungi autorizzazione" e poi "Collega policy".
8. Nella barra di ricerca selezionate e spuntate tutti i servizi AWS di cui la vostra funzione avrà bisogno (AmazonDynamoDBFullAccess, AmazonRekognitionFullAccess, CloudWatchLogsFullAccess)
9. Chiudete la pagina IAM e tornate alla funzione Lambda.

### API Gateway
1. Accedete alla console e ricercate il servizio API Gateway.
2. Dal pannello laterale selezionate "API" e cliccate su "Crea API".
3. Selezionate API REST e cliccate "Crea".
4. Una volta creata definite una risorsa, ovvero il percorso relativo della vostra API (es. /detect_labels).
5. Cliccate sulla risorsa e poi su "Crea metodo".
6. Selezionate il metodo desiderato (POST), il tipo di integrazione (Lambda) e sotto selezionate la funzione che avete creato in precedenza (DetectLabels), infine cliccate "Crea metodo".

### DynamoDB
1. Accedete alla console e ricercate il servizio DynamoDB.
2. Dal pannello laterale selezionate "Tabelle" e cliccate su "Crea tabella".
3. Date un nome (DetectLabelsTable) e indicate una chiave di partizione e il suo tipo (String), ovvero la chiave primaria nel mondo dei database relazionali, infine cliccate "Crea Tabella".


### S3 Bucket
Il servizio S3 non è stato utilizzato per realizzare la funzionalità che abbiamo preso in esempio pertanto si farà riferimento all'altra parte dell'architettura.


    