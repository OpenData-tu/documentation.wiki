```
# Revision Log
#
# May 19th - Initially created by Paul Wille
#
# ===================================
```

# ETL-Framework Usecases and Requirements

This part of the documentation will try to cover the reuqirements for the *ETL-framework* and not the ETL-process itself.

As agreed upon in the Meeting at May 18th, 2017 <**please insert wiki link**> we shall build **a framework**, that allows a bunch of usecases regariding the type of inserting data to our system. Each of them shall be met by providing capabilities within our framework to the end-user/data provider, in a way that independent of the usecase each data-sorce can be inserted with the least possible coding- and configuration-effort and by using as many reusable components provided by our framework. 

## Recurring task when uploading / possible reusable components

### Extracting data 
Getting the data in the provided form (and format) will be similar in many cases. This has two components

#### Trasnport way/protocoll
Possible ways of receiving the data could be:

* FTP-File-Server
* HTTP(S) access to resource
* API access to resource
* [...]

#### Data formats
Data formats can aswell vary but the most common will probably be:

* JSON
* CSV/SSV/TSV
* XML
* XLS
* Data being present in a way that is difficult to machine-read/parse
  * Within a normal HTML-page
  * Inside a PDF document
  * (Plain)text of any kind

### Unit conversion

Data-points of sensors can be of many kind. Units will occur in many different contexts and can mean a different thing (which is probably more of a schema-issue within the data-storage component) and therefore a context has to be provided. On the other hand units will often be supplied in formats that need to be converted (e.g. using non-metric units for length, mass, volume,  etc. is probably to avoid). 

### Reformating given data to expected data format
Given a schema that makes sence from a data-storage view (e.g. defining a relation between sensors, sensor-stations, concrete measurements and all their geo-location and point in time) data-sources will need to be reformatted to meet the requirements of the data-storage and therefore the gateway, that controlls this and accepts requests. 


## Different Usecases
The Overall usecases of insertion are the following:

* imported in a specific schedule repeatedly (frequence should be abstracted)
* crawl data for a given time-period in the past for which there is data available 
* ad-hoc uploading data (data that is present and shall be uploaded bulkwise)

Obviiously the framework to implement must allow them all. While in case of ad-hoc uploading a component within the uploading-framework may not be needed as calling the API with uploading-requests may be sufficient the other cases will need a controller/scheduler-infrastructure of some kind. 

Therefore we will have to think about and implement an infrastructure for handling and automatically performing importing-tasks with a given configuration for a data-source. 

## Consequential Requirements for the framework 

### ETL Pipeline

Our framework must provide core components for the import-process that can be used by many single importing processes aswell as a controlling infrastructure that schedules and automates importing. 

[...]

### Interfaces to the datastorage

At the end of the ETL-pipeline/process will stand the final insertion of datapoints into the storage-comonent of whatever form and in whatsoever format. The framework in the end has to validate the outcome of the ETL-pipeline