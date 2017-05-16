# Open Data APIs

Version 0.1

|Date|Name|Changes| 
|----|-----|---|
| 2017-05-16 |Nico Tasche | initial Version 0.1

## 1. Preface

This Document discribes Dataformat and API to be used with the elastic search database.

## 2. Elastic Search Data format

|Field|Value|
|----     |---                                                              |
|Index    | country code + name of data provider                                            |
|doctype  | type of data which is beeing saved                               |
|timestamp| time when data has been safed in this database                  |
|timestamp_data| timestamp from datasource                                  |
|provider | name of data provider                                           |
|station  | name of messurement station                                     |
|location | location as object representation lat and lon explicitly named  |
|height(optional) | height in meter above                                   |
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
