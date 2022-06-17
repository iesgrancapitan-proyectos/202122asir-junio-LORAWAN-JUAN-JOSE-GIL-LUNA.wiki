### 8.1.- Grado de consecución de objetivos
_Actualmente, todos los objetivos se han cumplido. Quizás la mejora en los resultados se podría scriptear pero es mas complicado._  

### 8.2.- Problemas encontrados
_Hubo problemas con The Thing Stack, que propiciaron al cambio de Chirpstack para facilitar el manejo de los datos con los decoder y problemas de librerías. The thing Stack ponia un limite de caracteres a los decodificadores de los sensores por el cual el decodificador que ofrecia el fabricante no funcionaba. En cambio, con Chirpstack pudimos aplicar los decoder correctamente. Si quiere ver la diferencia entre Chirpstack y The thing Stack, aquí está el documento del motivo del cambio:_  

[Documento de cambio The thing stack a Chirpstack.](Chirpstack_vs_Thethingstack)

### 8.3.- Futuras mejoras
_El proyecto ya desarrollado, puede tener mejor visión de los resultados en vez de en csv, con influxdb, node-red, MQTT y grafana. El motivo por el que no se han usado estos en este proyecto es porque otros proyectos ya estaban realizando esta misma tarea de mostrar con grafana los resultados, por lo que este proyecto se centra en las conexiones de red y como funciona lorawan con los sensores._