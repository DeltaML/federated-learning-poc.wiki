# Description




## API
### Get new trained model
**Input**
``` bash

curl -X POST \
    -H "Content-Type: application/json" \
http://model_buyer_host:9090/model
```
**Output**
``` json
{
    "id":1
}
```
### Get prediction
**Input**
``` bash
curl -X GET \
    -H "Content-Type: application/json" \
http://model_buyer_host:8080/prediction
```
**Output**
``` json
{
    "id":1
}
```

## Configuration

``` python3

config = {
    'server_register_url': "http://cte_federated_trainer:8080/model",
    'key_length': 1024,
    'port': 9090,
    'active_encryption': False
}
```

### Configuration details

- server_register_url: __TODO__
- key_length: __TODO__
- port: __TODO__
- active_encryption: __TODO__
