```
|Version|Date|Modified by|Summary of changes|
|-------|----|-----------|------------------|
| 0.1   | 2017-05-29 | Paul Wille | initial Version

```

# Relational Database for Datasource Metadata

We decided to habe a separate system component to manage the metadata of data-sources that shall be imported and that already have been or are ongoingly imported. This system fulfills several tasks, that are important for organizing the importing/ETL-process, somehow connect the ETL-framework with our data-storage-component and give potential external/new users a graphical interface to upfront register and describe new datasources.

It is important to state, that this system and the related database will use a *relational schema*, although the imported sources will not be saved in such manner. Therefore the given schema is only a relational modeling of the structur of sensor data.

## Purpose of this system
### Register Sources
system knows whats coming, has info

metadata, schedules etc


### Enable validation for the importing/ETL-process



## Further potential functionality 
Furthermore this system would aswell be the place for other future improvements and additional information about our open-data sytem. 

As this system is the place, a user registers and describes data-sources it would also be a good place to contain:

* documentation of the framework 
* potential authentication-management (tokens for source etc)
* administration of sources
