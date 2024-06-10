Iniziamo a capire come configurare i vari servizi per permettere il funzionamento del progetto. Il tutto può essere fatto comodamente dalla console fornita da AWS oppure mediante CLI. In questo mini tutorial si prenderà in considerazione l'uso della console e verranno fatti degli esempi usando le configurazioni dei servizi utilizzate per implementare la funzionalità principale del progetto.

**NOTA:** Ovviamente le seguenti operazioni richiedono che abbiate un account AWS.

### Lambda Functions

1. Accedete alla console e ricercate il servizio Lambda.
2. Dal pannello laterale selezionate "Functions" e cliccate su "Crea funzione".
3. Date un nome alla funzione (DetectLabels) e selezionate Python 3.12 come linguaggio.
4. Nella sezione del codice copiate il codice fornito nella sezione aws del repository oppure cliccate "Carica da" e importate il file DetectLabels.py.
5. Selezionate il pannello "Configurazione" e poi dal menù a sinistra cliccate "Permessi".
6. Selezionate il "ruolo" della vostra funzione (DetectLabels-role-efu6rd2x).
7. Nella pagina in cui verrete reindirizzati (IAM) andate nella sezione "Policy di autorizzazione" e cliccate "Aggiungi autorizzazione" e poi "Collega policy".
8. Nella barra di ricerca selezionate e spuntate tutti i servizi AWS di cui la vostra funzione avrà bisogno (AmazonDynamoDBFullAccess, AmazonRekognitionFullAccess, CloudWatchLogsFullAccess)
9. Chiudete la pagina IAM e tornate alla funzione Lambda.

### CloudWatch
1. Questo servizio viene automaticamente integrato alle vostre funzioni Lambda, se così non fosse, basterà aggiungere la relativa policy come visto nel punto 8. della Lambda functions.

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
Il servizio S3 non è stato utilizzato per realizzare la funzionalità che abbiamo preso in esempio, pertanto si farà riferimento all'altra parte dell'architettura.

1. Accedete alla console e ricercate il servizio S3.
2. Dal pannello laterale selezionate "Bucket" e cliccate su "Crea bucket".
3. Nominate il bucket (AuthFace) e cliccate "Crea bucket".

Abbiamo due modi per caricare oggetti sui bucket S3:
1. Caricare manualmente immagini nel bucket cliccando su "Carica" e aggiungendo i vostri file.
2. Caricare immagini in modo programmatico.

Per quanto riguarda il secondo punto dobbiamo:

1. Definire un'API su API Gateway.
2. Creare una risorsa **/{bucket}/{filename}**.
3. Creare un metodo con integrazione AWS, specificando, regione (definita nel vostro account), servizio (Simple Storage Service S3) e metodo (PUT).
4. Selezionare come "Tipo di operazione" "Utilizza sostituzione percorso" e inserite il percorso della vostra API ({bucket}/{filename})
5. Aprire il servizio IAM e create un nuovo ruolo (RekognitionAPIGatewayRole)
6. Creare una policy inline, selezionando, servizio (S3), Operazioni concesso (PutObject) e per le Risorse cliccare "Aggiungi ARN" in cui dovrete incollare l'ARN del bucket con cui volete lavorare, infine nominare la policy creata.
7. Tornare alla creazione del metodo su API Gateway e incollare l'ARN del ruolo appena creato nella sezione "Ruolo di esecuzione" e infine cliccare su "Crea metodo".
8. Cliccare sul metodo PUT creato, andare alla sezione "Richiesta di integrazione", cliccare "Modifica", selezionare "Parametri del percorso URL" e inserire due parametri: bucket mappato da method.request.path.bucket e filename mappato da method.request.path.filename e infine premere "Salva".
9. Dal panello laterale selezionare "Impostazioni API", poi su "Tipi di supporto binari" cliccare "Gestisci tipi di supporti" e aggiungete image/png e image/jpeg, cliccare "Salva".

Ora la vostra API è pronta ed ogni volta che verrà richiamata usando il metodo PUT con l'immagine nel corpo della richiesta, avverrà un caricamento sul bucket S3.

### Amazon Rekognition
Infine configuriamo il servizio principale. Il passaggio che vedremo servirà solo per implementare il riconoscimento facciale, quindi, inerente alla seconda funzionalità del progetto. Inoltre, in questo caso converrà utilizzare la CLI piuttosto che la console.
1. Accedere al Command Prompt del vostro pc.
2. Digitare il comando `aws rekognition create-collection --collection-id faces`
3. Chiudere il Command Prompt.

**NOTA:** La tabella DynamoDB che contiene gli ID delle immagini degli utenti autorizzati conterrà un solo campo, ovvero la chiave di partizione, e sarà proprio questo ID, che sarà possibile generare chiamando il servizio index_faces di Amazon Rekognition a cui dovremmo passare:

    Image={
            'S3Object': {
                'Bucket': bucket,
                'Name': key
            }
        },
    CollectionId="faces"  # collezione creata su rekognition