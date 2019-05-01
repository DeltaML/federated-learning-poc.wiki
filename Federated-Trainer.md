# Description

![image](https://drive.google.com/uc?export=view&id=1c6qhZ8_rl8OfrBmRAsfXTRvJMehQyryI)

## API
### Register new data owner
**Input**
``` bash

curl -X POST \
    -H "Content-Type: application/json" \
    -d '{
    	  "u_id": "a60c3208-5234-11e5-96df-68f72800aadd"
    	  "state": "OK"
      }' \
http://federated_trainer_host:8080/dataowner
```
**Output**
``` json
{
    "id":1
}
```
### Get data owners registered
**Input**
``` bash
curl -X GET \
    -H "Content-Type: application/json" \
    -d '{
    	  "u_id": "a60c3208-5234-11e5-96df-68f72800aadd"
    	  "state": "OK"
      }' \
http://federated_trainer_host:8080/dataowner
```
**Output**
``` json
{
    "id":1
}
```
### Train model
**Input**
``` bash
curl -X GET \
    -H "Content-Type: application/json" \
    -d '{
    	  "type": "LINEAR_REGRESSION",
    	  "call_back_endpoint": "URL_MODEL_BUYER",
          "call_back_port": 9090,
          "public_key": "XXXXXXXXXXXXXXXX"

      }' \
http://federated_trainer_host:8080/model
```
**Output**
``` json
{
    "id":1
}
```

## Configuration
``` python3
ACTIVE_ENCRYPTION = False
N_ITER = 100 # El numero de iteraciones aceptables utilizando PheEncryption por ahora es 4
DATA_OWNER_PORT = 5000
``` 
### Configuration details
- ACTIVE_ENCRYPTION: _TODO_
- N_ITER: _TODO_
- DATA_OWNER_PORT: _TODO_
