# DB Adapter API

**POST** /mydb_adapter_layer/result/

Body request: 

```json
{
 "context": {
               "comune": "",
              "comune.original": "",
              "checkin":"",
              "checkin.original": "",
              "subject":"",
              "subject.original": "",
              "region": "",
              "region.original": "",
              "poi_activity_from": "",
              "poi_activity_from.original": "",
              "poi_activity_to": "",
              "poi_activity_to.original": "",
              "path_number": "",
              "path_number.original": "",
              "information": [],
              "information.original": [],
              "shop_enum": "",
              "shop_enum.original": "",
              "path_difficulty": "",
              "path_difficulty.original": "",
              "info_equipment": "",
              "info_equipment.original": "",
              "durata": "",
              "durata.original": ""
            },
  "request_parameters": {
                          "ordinal": 1.0,
                          "type": "result",
                          "intentName": "save",
                          "user_id": "0"
                        },
  "query": 0
}
```

Response: **200**

```json
{
  "results": [
             {
               "name": "",
               "lat_1": 0.0,
               "long_1": 0.0,
               "type": "",
               "accomodation_type": "",
               "start_hour": "",
               "end_hour": ""
              }],
  "addresses": [
               {
                 "street": "",
                 "number": "",
                 "city": "",
                 "province": ""
               }]
}
```

or

```json
{
  "results": [
             {
               "name": "",
               "lat_1": 0.0,
               "long_1": 0.0,
               "lat_2": 0.0,
               "long_2": 0.0,
               "type": "",
               "path_from": "",
               "path_to": "",
               "time": 0.0,
               "path_length": 0.0,
               "path_difficulty": ""
              }],
  "addresses": [{}]
}
```

or 

```json
{
  "results": [
             {
               "name": "",
               "lat_1": 0.0,
               "long_1": 0.0,
               "type": "",
               "shop_enum": ""
              }],
  "addresses": [
               {
                 "street": "",
                 "number": "",
                 "city": "",
                 "province": ""
               }]
}
```

or

```json
{
  "results": [
             {
               "name": "",
               "lat_1": 0.0,
               "long_1": 0.0,
               "type": ""
              }],
  "addresses": [
               {
                 "street": "",
                 "number": "",
                 "city": "",
                 "province": ""
               }]
}
```

Response: **404**

Response: **500**
