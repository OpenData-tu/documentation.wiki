Version 0.1

|Version|Date|Modified by|Summary of changes|
|-------|----|-----------|------------------|
| 0.1 | 2017-05-29 |Nico Tasche | Initial version

# Architecture of Database backend
## Introduction
This document describes the basic architecture of the database system, which holds the collected open environment data.
## Architecture Overview
```
TODO: put in a drawing of the architecture overview
```
The database backend consists of two databases.
1. Relational Database
2. A NoSQL Database as a data lake, is being used to hold all collected data from the data sources

### The Relational Database
The relational database holds metadata about the data sources as well as configuration data and security information and serves as an abstraction layer to Elasticsearch

### The NoSQL Database
The NoSQL database serves as a data lake and holds all the collected data
#### Requirements
- scale-able in the range of petabyte in size
- hundred of thousands of requests per minute
- high availablility
- partition tolerance
- immediate consistency is NOT necessary
#### Chosen Database
For the project Elasticsearch has been chosen, cause it is very scale-able and fast. It is a horizontally scaling database which uses inverted indices for full text searches and b-k-d-trees for numerical and geo-spatial data.
