
Version 0.2

|Date|Name|Changes| 
|----|-----|---|
| 2017-05-16 |Nico Tasche | initial Version 0.1
| 2017-05-24 |Nico Tasche | elastic for scale 0.2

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

## Elastic architecture to scale
To make elastic search scale to infinity there are serveral aproches

1. Do not allow infinity sized indexes, because it just doesn't work
2. adjust number of shards based on data source, so there has to be a way of adjusting the number via an user interface maybe
3. use replica to improve search/read performance
4. create multiple clusters if necessary to avoid network problems

### Allow no infinity sized indexes
For why it is a bad idea to use big indexes see: 
[Elastic Search: Design for Scale](https://www.elastic.co/guide/en/elasticsearch/guide/current/scale.html)

Basiclly you have to make sure, the index size is finit. The best way of doing that is to limit the index by limiting the timeframe for which it holds data.
To hold data from the german wheather service it might be a good idea to seperate the indicies by month, or even by day. For example: 
```
index name: dwd_2017_03
```
This index would contain all the data for the whole march of 2017. If the number of sensors for one data provider increases, it still is possible to increase the number of primary shards for the next month or even make indexing even more fine by seperating by day as well:
```
index name: dwd_2017_03_21
```