### 5.1. Diseño general
_La idea es tener un sistema en el cual los profesores puedan monitorizar el ambiente de las aulas, tanto en temperatura, humedad, CO2, etc. Para ello disponemos de los sensores adeunis y Milesight. El sensor Milesight tiene para mirar por NFC la temperatura actual y demás, pero el resto de sensores si están repartidos por las diferentes aulas, no se pueden mirar por NFC ni tampoco tener control sobre ellos. Entonces, la idea es tener algun sitio donde poder almacenar la información o al menos consultarla._

![Diseño general](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LOWARAN-JUAN-JOSE-GIL-LUNA/blob/main/Esquemas/Diseño_General_Proyecto.jpg)

### 5.2. Diseño detallado
_Para nuestro problema, hemos llegado a la conclusión de que la mejor manera es la siguiente:_

![Diseño detallado](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LOWARAN-JUAN-JOSE-GIL-LUNA/blob/main/Esquemas/Diseño_proyectov2.jpg)

_Disponemos de una serie de sensores repartidos por diferentes aulas. Estos sensores se conectan por la red Lorawan al gateway del instituto. A través de internet, el gateway envia la información a un servidor debian/ubuntu en el que se esta ejecutando docker con una instancia de PostgreeSQL y Chirpstack. Chirpstack interpreta y decodifica esa información, aportando los resultados a un archivo json.  A partir de aqui, tenemos dos opciones:_

1) Los datos decodificados son enviados a influxDB y transmitidos por MQTT a nodered, el cual envia a grafana los datos para plotear las graficas de los datos.
2) Los datos en Json son almacenados en un archivo descargado de chirpstack, separado del resto de información y en excel se muestran las gráficas para generar informes.