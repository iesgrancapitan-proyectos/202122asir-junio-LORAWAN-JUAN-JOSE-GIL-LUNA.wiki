## Motivos de cambio de servidor

_Durante la instalación the The things Stack hemos tenido varios problemas, entre ellos, el propio cloud que ellos ofrecen no admite un decoder de los fabricantes de adeunis por límite de caracteres que la propia plataforma impone._  
Otro motivo por el que no hemos podido instalar The thing Stack en el servidor es porque durante la instalación requieren de ciertos paquetes y librerias que ya no se encuentran en los repositorios de ubuntu/Debian._  

---

### The thing Stack vs Chirpstack

Buscando información sobre ambos, los dos se usan para recursos muy parecidos. Ambos se usan para soluciones IoT, ambas soluciones usan de base el loraserver.  
Pero entonces, ¿cual es mejor?  
Nos hemos encontrado con una serie de limitantes de The things Stack. Este tiene una versión de pago dentro de su propia plataforma, la cual hace la escalabilidad de la plataforma limitada, mientras que dentro del servidor Chirpstack, no tenemos este problema. Otro de los fallos the Things Stack, es el problema que tiene con los decodificadores. El propio programa tiene un límite de caracteres, por el cuál los propios programadores y usuarios de la plataforma no pueden llegar a desarrollar como ellos quiren los Decoder.  

Por lo tanto, tanto chirpstack como the things stack, son buenos servidores IoT pero Chirpstack tiene mucho mas potencial y funcionalidad.  

En este punto nos encontramos que dentro de los perfiles de los propios dispositivos, podemos implementar muchísimas mas cosas, como InfluxDB, MQTT, AWS, Azure, ThingBoard, Semtech lora cloud...  
Chirpstack al no tener una version community diferenciada con la comercial, todas las implementaciones y todo lo que saquen nuevo, podrá ser disfrutado por los usuarios.