# Authorship

|Version|Date|Modified by|Summary of changes|
|-------|----|-----------|------------------|
| 0.2.1 | 2017-07-10 | Ahmad Jawid Jamiulahmadi | Added the remaining default topics |
| 0.2   | 2017-07-10 | Oliver Bruski | Added the docker images |
| 0.1   | 2017-07-09 | Andres Ardila | First draft |

# Data Importers

| Name | Frequency | Docker Image | Kafka Topic Name |
|------|-----------|--------------|------------------|
|BLUME|Daily|[aardila/blume](https://hub.docker.com/r/aardila/blume/)|BLUME|
|LuftDaten|Daily|[ahmadjawidjami/luftdaten_info_importer](https://hub.docker.com/r/ahmadjawidjami/luftdaten_info_importer/)| weatherData
|BFS UV-Strahlung|Daily|[olib10/bsf-uv-importer](https://hub.docker.com/r/olib10/bsf-uv-importer/)|variable: KAFKA_TOPIC|
|Brandenburg Air quality|Daily|[ahmadjawidjami/brandenburg_airquality_importer](https://hub.docker.com/r/ahmadjawidjami/brandenburg_airquality_importer/)| brandenburg
|Umwelt Bundesamt|Daily|[ahmadjawidjami/umwelt_airquality_importer](https://hub.docker.com/r/ahmadjawidjami/umwelt_airquality_importer/)| airQualityGermany
|Pegel Online|15-minute intervals|[ahmadjawidjami/pegel_online_importer](https://hub.docker.com/r/ahmadjawidjami/pegel_online_importer/)| waterLevel
