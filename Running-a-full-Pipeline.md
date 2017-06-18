|Version|Date|Modified by|Summary of changes|
|-------|----|-----------|------------------|
| 0.2   | 2017-06-18 |Rohullah & Jawid | describing the data importer in detail
| 0.1   | 2017-06-15 |Nico Tasche | initial Version

Just a starter:

# Importer
## Weather Data Importer + Kafka Data Producer Project
- WeatherDataImporter + Data Producer for Kafka Queue is part of our extensible ETL framework.
- Weather Data for Berlin, Germany (OK Lab Stuttgart project) is used as a data source.
  - Possible Measurements:
      * Humidity
      * Temperature
      * Pressure
- Spring Cloud Task: a single 'Job' and single 'Step'
- Data model: the importer converts the data into our required data format [as already documented here](https://github.com/OpenData-tu/documentation/wiki/Open-Data-APIs-for-Input-Data)
- Producer for Kafka Queue: writes the data into Kafka queue with a specific topic.




# Kafka
start kafka and zookeeper
# Consumer
Project: kafkaToElasticsearchConsumer
# Elasticsearch
make docker stuff
# Access Server

```
TODO: write a shell script
```