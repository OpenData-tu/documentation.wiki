# Open Data APIs

|Version|Date|Modified by|Summary of changes|
|-------|----|-----------|------------------|
| pre0.3  | 2017-06-06 | Nico Tasche | already revised version of the example, rest is following next week, after my seminar presentation
| 0.2a  | 2017-05-29 | Andres Ardila | Added comments/suggestions + minor formatting & spelling fixes to original text
| 0.2   | 2017-05-24 |Nico Tasche | started describing datamodel for worker service  output 0.2
| 0.1   | 2017-05-16 |Nico Tasche | initial Version


## 1. Preface

This document describes the data format and API to be used with the Elastic search database.

## 2. Data Model

Our data model consists of a shallow hierarchy, which allows no deep trees.

### Tier 1:
Tier 1 fields are necessary for each entry in the database.

|Field|Value|
|----     |---                                                              |
|`source_id`   | country code + name of data provider
|`device`   | name for the device, for example name of a weather station
|`timestamp`| time when data has been saved in this database                  |
|`timestamp_record`| timestamp from datasource on when the measurement has been taken place
|`location`| location as object representation lat and lon explicitly named  |
|`license`| license is mandatory, even when it is empty, ore unknown  |

### Tier 2:
Tier 2 fields contain the actual data, which is a array

|Field|Value|
|----     |---                                                              |
|`sensor`    | Sensors may be physical devices, computational methods, a laboratory setup
|`observation_value` | value |
|optional types| any kind of optional type like sensor quality etc. Optional types must be consistent across all data points for one data source a is defined in the meta data database|
```JSON
Sample with Luftdate.info
{
    "source_id": "luftdaten_info",
    "device": "141",
    "timestamp": "2017-06-06T00:02:10",
    "timestamp_record": "this is gonna be the timestamp, when the data is included into the database",
    "location":{
        "lat": 48.779,
        "lon": 9.160
    },
    "licence": "gotta find out",
    "sensors" : {
        "temperature": {
            "sensor": "BME280",
            "observation_value:" : 17.62
            },
        "humidity": {
            "sensor": "BME280",
            "observation_value:" : 76.34
            }
    },
    "extra":{
        "location": "65"
    }    
}
```

```
TODO:
Open questions:
* Do we allow more than one Sensor with the same kind of data per datapoint?
* Lat/lon are usually (in GeoJSON and many APIs) represented as a pair of  floats or doubles in a Cartesian plane
e.g. `location: [13.3242, 52.2345]`
note this is in reverse order, i.e. it represents the point (x,y) on the surface of the earth and not lat/lon
This could potentially require less transformation/integration since this format is already commonly used (AA)
```


## 3. Units
#### General
Units are defined in there doctype. Every dataset has to be converted to the defined Unit. If possible Si- Units are being used.
#### Time
> The below can be written more concisely to simply say that time must be an [ISO 8601 compliant datetime format](https://en.wikipedia.org/wiki/ISO_8601#Combined_date_and_time_representations) (preferably one with time zone information included) (AA)

Time is internally being saved in UTC, milliseconds since epoch.
To safe time use the following formate:

`YYYY-MM-DDThh:mm:ss.fffZ`

If sufficient, `hh:mm:ss.fff` does not need to be supplied.

If necessary `YYYY-MM-DDThh:mm:ss.fff+02:00` can be used, to supply time from a different timezone. This example safes the time CEST (MESZ Summertime). It is internally converted to UTC.


# Obsolete for now:

## 2. Elastic Search Data format

|Field|Value|
|----     |---                                                              |
|Index    | country code + name of data provider                                            |
|`doctype`  | type of data which is being saved                               |
|`timestamp`| time when data has been saved in this database                  |
|`timestamp_data`| timestamp from datasource                                  |
|`provider` | name of data provider                                           |
|`station`  | name of measurement station                                     |
|`location` | location as object representation lat and lon explicitly named  |
|`height` (optional) | height in meter above sealevel                          |
|`doc_type_spec` | All doctype specific values                                |


#### Basic elastic search document creation
```JSON
/index/doctype/
{  
  "provider":         "data_provider",
  "station":          "data_recording_station",  
  "timestamp":        "YYYY-MM-DDThh:mm:ss.fffZ",
  "timestamp_data":   "YYYY-MM-DDThh:mm:ss.fffZ",
  "location": {
    "lat":     "float",
    "lon":     "float"
  }
}
```
##  4. Doctypes
### 4.1. Weather
#### 4.1.1. Rain

1. Doctype: rain
2. Unit: mm/m^2
3. Example:

```
TODO: Rework Example
```

Saving a unit of rain from the German weather service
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
