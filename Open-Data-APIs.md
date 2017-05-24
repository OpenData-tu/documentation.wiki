# Open Data APIs

Version 0.2

|Date|Name|Changes| 
|----|-----|---|
| 2017-05-16 |Nico Tasche | initial Version 0.1
| 2017-05-24 |Nico Tasche | started discribing datamodel for worker service  output 0.2

## 1. Preface

This Document discribes Dataformat and API to be used with the elastic search database.

## 2. Data Model

Our Datamodel consists of a shallow hierachy, which allows no deep trees.

### Tier 1:
Tier 1 fields are neccessary for each entry in the database.
|Field|Value|
|----     |---                                                              |
|source_id    | country code + name of data provider
|device    | name for the device, for example name of a wheather station
|timestamp| time when data has been saved in this database                  |
|timestamp_data| timestamp from datasource on when the messerment has been taken place
|location | location as object representation lat and lon explicitly named  |
|license | license is mandatory, even when it is empty, ore unknown  |

### Tier 2:
Tier 2 fields contain the actual data, which is a array
|Field|Value|
|----     |---                                                              |
|sensor    | Sensors may be physical devices, computational methods, a laboratory setup
|observation_type | describes an observation type: like rain, uv-index, etc. |
|observation_value | value |
|optional types| any kind of optional type like sensor quality etc. Optional types must be consistant accross all data points for one data source a is defined in the meta data database|
```JSON
{  
  "source_id":         "GermanWhetherService",
  "device":          "Hamburg Unterdorf 1d",  
  "timestamp":        "2017-05-10T10:56:21.511",
  "timestamp_data":   "2017-05-10T3:48:01.500",
  "location": { 
    "lat":     40.722,
    "lon":    -73.989
  },
  "license": "Apache 2.0",
  "sensors": [
    {
      "sensor": "SuperDuperUVSensor",
      "observation_type": "uv-index",
      "observation_value": "5"
    },
    {
      "..."
    }
  ]
}
```

```
TODO: 
Open questions: Do we allow more then one Sensor,
with the same kind of data per datapoint?
```


## 3. Units
#### General
Units are defined in there doctype. Every dataset has to be converted to the defined Unit. If possible Si- Units are beeing used.
#### Time
Time is internaly beeing saved in UTC, milliseconds since epoch.
To safe time use the following formate:

`JJJJ-MM-DDThh:mm:ss.fffZ`

If sufficient, `hh:mm:ss.fff` does not need to be supplied.

If nessecary `JJJJ-MM-DDThh:mm:ss.fff+02:00` can be used, to supply time from a different timezone. This example safes the time MESZ-Summertime. It is internaly converted to UTC.

##  4. Doctypes
### 4.1. Wheather
#### 4.1.1. Rain

1. Doctype: rain
2. Unit: mm/m^2
3. Example:

```
TODO: Rework Example
```

Saving a unit of rain from the german weather service
```JSON
/de_dwd/rain
{  
  "provider":         "GermanWhetherService",
  "station":          "Hamburg Unterdorf 1d",  
  "timestamp":        "2017-05-10T10:56:21.511",
  "timestamp_data":   "2017-05-10T3:48:01.500",
  "location": { 
    "lat":     40.722,
    "lon":    -73.989
  },
  "value": 138
}
```

# Obsolet for now:

## 2. Elastic Search Data format

|Field|Value|
|----     |---                                                              |
|Index    | country code + name of data provider                                            |
|doctype  | type of data which is beeing saved                               |
|timestamp| time when data has been saved in this database                  |
|timestamp_data| timestamp from datasource                                  |
|provider | name of data provider                                           |
|station  | name of messurement station                                     |
|location | location as object representation lat and lon explicitly named  |
|height(optional) | height in meter above sealevel                          |
|doc_type_spec | All doctype specific values                                |


#### Basic elstaic search document creation
```JSON
/index/doctype/
{  
  "provider":         "data_provider",
  "station":          "data_recording_station",  
  "timestamp":        "JJJJ-MM-DDThh:mm:ss.fffZ",
  "timestamp_data":   "JJJJ-MM-DDThh:mm:ss.fffZ",
  "location": { 
    "lat":     "float",
    "lon":     "float"
  }
}
```


#### Example:
```JSON
/de_dwd/rain
{  
  "provider":         "GermanWhetherService",
  "station":          "Hamburg Unterdorf 1d",  
  "timestamp":        "2017-05-10T10:56:21.511",
  "timestamp_data":   "2017-05-10T3:48:01.500",
  "location": { 
    "lat":     40.722,
    "lon":    -73.989
  },
  "value": 138
}
```
