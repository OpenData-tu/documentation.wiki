
Version 0.1

|Date|Name|Changes| 
|----|-----|---|
| 2017-05-16 |Nico Tasche | initial Version 0.1

# Elastic Search Good To Know
This is a collection of good to know stuff which is specialized for the Open Data Database structure used in this project.

## search basics
Elastic Search works with "Indices" and "Doctypes".

To get all data from one indice with a special doctype just write:
``` 
GET /index/doctype/search
```

You can remove the doctype to get all data from that indice 
``` 
GET /index/search
```

You can use _all as an indice to get everything with one doctype
``` 
GET /_all/doctype/search
```

You can use indece* as an indice to get everything with one doctype and a subset of indecies.
For example:
index1: de_dwd
index2: de_dlr
``` 
GET /de_*/rain/search
```
Returns all the rain data from index de_dwd and de_dlr

## Mappings
Elastic search takes about everything as data. If data is beeing POSTed with an unknown index and doctype, elastic search creates a new index and doctype and tries to identify a mapping for the data. For that reason it is useful to precrate an index to define all important datatypes.

For example, to create an index for dwd for the rain doctype it is possible to create it as follows:
```JSON
PUT /de_dwd1
{
  "mappings": {
    "rain": {
      "properties": {
        "location": {
          "type": "geo_point"
        },
        "timestamp":{
            "type": "date"
          },
          "timestamp_data": {
            "type": "date"
          }
      }
    }
  }
}
```
This mapping makes sure timestamps are recognized as date format and location is a geolocation point.