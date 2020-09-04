# DB Adapter API

**POST** /mydb_adapter_layer/result/

Body request: `{
 'context': {
              'comune': string,
              'comune.original': string,
              'checkin': string,
              'checkin.original': string,
              'subject': string,
              'subject.original': string,
              'class_to': string,
              'class_to.original': string,
              'stop': string,
              'stop.original': string,
              'comune_from': string,
              'comune_from.original': string,
              'comune_to': string,
              'comune_to.original': string,
              'class_from': string,
              'class_from.original': string,
              'region': string,
              'region.original': string,
              'poi_activity_from': string,
              'poi_activity_from.original': string,
              'poi_activity_to': string,
              'poi_activity_to.original': string,
              'path_number': string,
              'path_number.original': string,
              'information': string,
              'information.original': string,
              'shop_enum': string,
              'shop_enum.original': string,
              'order': string,
              'order.original': string,
              'path_difficulty': string,
              'path_difficulty.original': string,
              'info_equipment': string,
              'info_equipment.original': string,
              'type_period': string,
              'type_period.original': string,
              'ordinal': int,
              'ordinal.original': int,
              'type': string,
              'type.original': string
            },
  'request_parameters': {
                          'ordinal': int,
                          'type': string,
                          'intentName': string
                        },
  'query': int

}`

Response:

> 200 `{'results': [{'name': string, 'lat_1': float, 'long_1': float, 'type': string, 'accommodation_type': string, 'start_hour': string, 'end_hour': string}], 'addresses': [{'street': string, 'number': string, 'city': string, 'province': 'string}]}` or `{'results': [{'name': string, 'lat_1': float, 'long_1': float, 'type': string, 'lat_2': float, 'long_2': float, 'path_from': string, 'path_to': string', 'time': float, 'path_length': float, 'path_difficulty': string}], 'addresses': [{}]` or `{ 'results': {'name': string, 'lat_1': float, 'long_1': float, 'type': string, 'shop_enum': string}], 'addresses': [{'street': string, 'number': string, 'city': string, 'province': string}`

> 404 `No results found to save!`
