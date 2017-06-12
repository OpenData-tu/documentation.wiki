````
#### Authorship

|Version|Date|Modified by|Summary of changes|
|-------|----|-----------|------------------|
|0.1    | 2017-06-12 | Paul Wille | Initial version|
````


# Scheduling of Importing Processes

Within our Open Data Network one important task is, to have importing processes the are defined as ETL-processes being scheduled. This requires a standalone system component that is responsible for keeping track of all sources that are still active and need recurring importing tasks to be triggered.

## Requirements

### Scheduling requirements
* types (interval, cronlike, weekdays etc)

### Dependencies and related other system components


## Location of Scheduler
The major design decision to be made when designing this component besides its functionality itself and the interfaces to other system components was, where it should reside. 

### Possible solutions
Basically we found three where possible solutions that would suit our system:

1. Having a scheduler component within our administration/configureation/metadata system that is related to the sources registered there
2. Having a scheduler component within the component that handles the deployment of importer tasks
3. Spring cloud


We decided to have a mix of both. The metadata and configuration management will take place in the relational metadata system and authors of importers register and configure their sources and importers there. That is why we decided, that the setting for importing-schedules and -intervals should also take plcae there. On the other hand it is desirable to keep the scheduling itself as close as possible to the component that handles the deployment and distribution of importing tasks. At the time of having to decide how to design the importer, we already agreed on using *Kubernetes* as system that will manage the deployment and distribution of importer tasks. Kubernetes [comes with a scheduler itself](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) that also provides an API. Therefore we decided that the settings for the intervall will take place within the configuration of data sources but the scheduling itself will be handled in kubernetes. The managemant-system will call the kubernetes-scheduler-API with the settings made by the user and kubernetes will handle the scheduling itself. 
