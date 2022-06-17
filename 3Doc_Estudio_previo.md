### 3.1. Estado actual

_Actualmente, en el instituto, el aula ateca dispone de una serie de sensores, los cuales no se dispone ni de documentación de su funcionamiento, funcionalidades, ni como se configuran etc._

_En otras instituciones como la universidad de córdoba, se estan desarrollando proyectos con sensores del mismo tipo que tiene el aula ateca al grupo del aula de transformación digital fiware. Dispone de una serie de sensores a través del campus y la ciudad, para controlar una serie de datos para el estudio de estos._

### 3.2. Estudio de soluciones existentes

_La universidad de Córdoba dispone the una plataforma Open-source basada en un servidor Thingsboard. Este administra desde redes Narrowband Iot como Lorawan o Sigfox. Para leer los datos utilizan APIS publicas a las que integrar con Grafana, influxdb y node-red. Muchos de los dispositivos que usan son ADEUNIS, y los gatway tienen su propia metrica, ya que tambien usan arduino programados por ellos. Tienen en la nube de things stack y luego node-red, grafana, influxdb que es donde se muestran y configuran los datos en local, seguramente en alguno de los servidores del centro de datos del Edificio Ramón y Cajal en C.U. Rabanales._  

_En nuestro instituto, al disponer de varios sensores IoT, tenemos el servidor del CPD en el que podemos crear un servidor para conectar los datos IoT de los sensores y crear nuestra propia red inteligente del interenet de las cosas con nuestro gateway. También, al ser un centro adjunto con AWS, habría posibilidad de pedir un plan de IoT para probar el propio servidor de AWS para IoT de forma gratuita para los estudiantes que vayan a realizar este proyecto._  

_Nuestro Gateway al ser privado, nuestra red se convertiría en una red privada. La ventaja es que nadie tiene acceso a los datos de nuestros sensores, pero no dispondríamos de una red tan extensa como la que tiene la universidad de Córdoba. Para alojarlo, con el CPD del instituto en una máquina virtual bastaría, no se necesitan unos requisitos de hardware muy potentes para poder administrar la red IoT. El software sería The things Stack o Chirpstack entre otros, dependiendo del que mejor nos convenga, instalado en un servidor debian o ubuntu._

