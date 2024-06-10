 In questa sezione analizzeremo le due funzioni Lambda che gestiscono i dati e le loro elaborazioni. Iniziamo con la funzione DetectLabels.

## DetectLabels

Si inizia importando le librerie e le funzioni di sistema necessarie. È importante sottolineare l'utilizzo di **boto3**, l'SDK di AWS per Python, che ci consente di accedere ai servizi AWS e alle loro funzionalità tramite codice.

    import json
    import base64
    import boto3
    import uuid
    from datetime import datetime

    rekognition = boto3.client('rekognition', region_name='eu-west-2')
    dynamodb = boto3.resource('dynamodb', region_name='eu-west-2')
    table_name = 'DetectLabelsTable'
    table = dynamodb.Table(table_name)

La funzione lambda_handler è l'entry point di default di una funzione Lambda, un po' come la funzione main di molti linguaggi di programmazione. Infatti, come è solito vedere, prende in ingresso dei parametri; event è il più importante, è un dizionario che ha una struttura diversa in base al servizio che comunica con la funzione Lambda.
Questa funzione invia il contenuto del campo body di event alla funzione detect_labels che restituirà i risultati dell'analisi. Di seguito tali risultati vengono inviati ad un'altra funzione per essere salvati su una tabella di DynamoDB.  
Al termine, vengono ritornati alla funzione principale lo status code e l'id associato all'analisi dell'immagine corrente. Se l'operazione è andata a buon fine si procede a preparare un dizionario che fungerà da risposta HTTP per il Raspberry. Tale risposta conterrà i dati che verranno mostrati sullo schermo LCD, quali, nomi delle etichette e grado di confidenza.

    def lambda_handler(event, context):

        response = detect_labels(event['body']) 
        status_code, image_uuid = save_detected_labels(response)
 
        if(status_code == 200):
       
            latest_names, latest_confidences = get_all_names_confidences(image_uuid)
        
            if not latest_names and not latest_confidences:
                body = "Data not found"
            else:  
                body = {
                    'names': latest_names,
                    'confidences': latest_confidences
                }
        else:
            body = "Some errors occurred"
    
    
        return {
            'statusCode': status_code,
            'body': json.dumps(body)
        }
    
La funzione detect_labels converte l'immagine nel formato base64 in bytes e, semplicemente, richiama il servizio di Amazon Rekognition per effettuare l'analisi. 

    def detect_labels(image_base64):
        image_bytes = base64.b64decode(image_base64)
        return rekognition.detect_labels(Image={'Bytes': image_bytes})

La seguente funzione è adibita all'organizzazione e al filtraggio dei dati dell'analisi in modo da essere salvati sul database correttamente e in un formato facile da interrogare. In particolare, si genera uno UUID relativo all'analisi dell'immagine, si prepara il timestamp e di seguito vengono usate due liste per contenere i dati di interesse, che, insieme alle informazioni precedenti, vanno a formare lo schema del documento da salvare sul database.

    def save_detected_labels(data):
    
       image_uuid = uuid.uuid4()
 
       date = data["ResponseMetadata"]["HTTPHeaders"]["date"]
       date_format = "%a, %d %b %Y %H:%M:%S %Z"
       datetime_object = datetime.strptime(date, date_format)
       timestamp = datetime_object.timestamp()
    
        
       name = []
       confidence = []
       categories = []
       parents = []
    
    
       for item in data["Labels"]:
           name.append(item["Name"])
           confidence.append(str(item["Confidence"]))
           categories.append(item["Categories"])
           parents.append(item["Parents"])
      
       res = table.put_item(
            TableName=table_name,
            Item={
                'detection_id':str(image_uuid),
                'nome': name,
                'accuratezza': confidence,
                'categorie': categories,
                'parents_label': parents,
                'timestamp': str(timestamp)
            }
        
       )
    
       return res["ResponseMetadata"]["HTTPStatusCode"], image_uuid
      
L'ultima funzione ci permette di ottenere l'ultima analisi effettuata, mediante query al database, e restituirla al Raspberry per mostrarla a video.

    def get_all_names_confidences(image_uuid):
    
        response = table.scan(
            TableName=table_name,
            FilterExpression='detection_id= :image_uuid',
            ExpressionAttributeValues={
                ':image_uuid': str(image_uuid),
            },
        )
    
   
        if 'Items' in response and len(response['Items']) > 0:
            latest_item = response['Items'][0]
            return latest_item['nome'], latest_item['accuratezza']
        else:
            return [], []

## FaceAuth
Questa funzione viene utilizzata per implementare la seconda funzionalità del progetto, ossia la verifica, mediante riconoscimento facciale, dell'autorizzazione di un utente, pertanto, utilizza la stessa foto inviata alla funzione precedente.

La parte iniziale riguarda sempre l'inclusione di librerie e funzioni di sistema con a seguire l'inizializzazione del servizi di AWS

    import boto3
    import json

    s3 = boto3.client('s3')
    rekognition = boto3.client('rekognition', region_name='eu-west-2')
    dynamodb = boto3.resource('dynamodb', region_name='eu-west-2')


    dynamodbTableName = 'sourceFaces' #AuthFaces degli esempi
    sourceFacesTable = dynamodb.Table(dynamodbTableName)
    bucket_name = 'input-faces'


La funzione lambda handler, preleva dai parametri della richiesta HTTP lo UUID dell'immagine e li usa per recuperarla dal bucket S3 in cui era stata salvata. Dopodiché, usando l'altro servizio di Amazon Rekognition, si va ad effettuare il riconoscimento facciale, confrontando tutti i volti della collezione. La risposta che ritorna contiene il campo FaceId, il quale, viene utilizzato per verificare se quell'utente fa parte degli utenti autorizzati salvati sulla tabella DynamoDB (in particolare nella tabella sono salvati gli UUID delle immagini, le quali, sono salvate sul bucket S3). Il risultato viene incorporato nella risposta HTTP per il Raspberry.

    def lambda_handler(event,context):
 
        objectKey = event['queryStringParameters']['objectKey']
        image_bytes = s3.get_object(Bucket=bucket_name,Key=objectKey)['Body'].read() 
    
        response = rekognition.search_faces_by_image(
            CollectionId='faces',
            Image={'Bytes':image_bytes}
        )
 
        for match in response['FaceMatches']:
            face = sourceFacesTable.get_item(
                Key={
                    'rekognitionid': match['Face']['FaceId']
                }
            )
       
            if 'Item' in face: 
                return build_response(200, {'Message':'Autorizzato'} )
        
        return build_response(401,{'Message':'Non autorizzato'})
   
Questa funzione viene utilizzata per creare una risposta HTTP
     
    def build_response(status_code,body=None):
        response = {
            'statusCode':status_code,
            'headers':{
                'Content-Type':'application/json',
                'Access-Control-Allow-Origin':'*',
            }
       }
    
        if body is not None:
            response['body'] = json.dumps(body)
        
        return response