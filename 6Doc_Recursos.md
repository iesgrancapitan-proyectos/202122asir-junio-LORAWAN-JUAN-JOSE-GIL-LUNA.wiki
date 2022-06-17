### 6.1. Herramientas hardware

![Sensor CO2](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Fotos%20Dispositivos/qualite-air-iot-co2-comfort.jpg)
1) Sensor ARF8373A  (CO2 ADEUNIS)

_Triple acción: Temperatura, Humedad, CO2._  
_Resumen Diario por tablas._  
_Indice, tiempo de aire con mala calidad, min/max/media de temperatura, humedad y CO2_  
_Opciones de configurarlo a traves del botón._  
_Luz indicador del estado del ambiente._  
_Compatible con admisión remota._  
_Producto a bateria_  
_Batería entre 5/10 años de vida._  
_Hasta 2km en zonas urbanas._  

![Sensor Luminosidad y presencia](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Fotos%20Dispositivos/ADE_ARF8276A_01.jpg)

2) Sensor ARF8276A (Presencia y luminosidad Adeunis)

_Cuatro funciones: Presencia, luminosidad, boton de alerta y contacto seco_  
_Un diseño de producto adaptado a cualquier medio ambiente_  
_Compatible con admisión remota._  
_Producto a bateria_  
_Compatible con KARE o KARE+ (plataforma de pago de adeunis)._  
_Certificación IP20_  
_Temperatura de funcionamiento -20ºC / +60ºC_  
_Compatible con Lorawan EU863-870_  
_Alerta de bateria baja_  
_Preparado para ser integrado en un muro_  
_Batería entre 5/10 años de vida._  
_Hasta 2km en zonas urbanas._  

![Sensor Temperatura y Humedad](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Fotos%20Dispositivos/ADE_ARF8275A_01.jpg)

3) Sensor ARF8275A (Temperatura y Humedad Adeunis)

_Funciones de boton de alarma y contacto seco._  
_Diseño adaptado a cualquier tipo de medio ambiente._  
_Temperatura operativa -20ºC / +60ºC_  
_Certificación IP20_  
_Compatible con Lorawan EU863-870_  
_Compatible con KARE o KARE+ (plataforma de pago de adeunis)._  
_Redundancia de datos._  
_Repeticion de alarma._  
_Bateria reemplazable._  
_Configuracion remota o local_  
_Batería entre 5/10 años de vida._  
_Hasta 2km en zonas urbanas._  

![Sensor Milesight](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Fotos%20Dispositivos/sensor-exterior-milesight-iot-lorawan-humedad-de-temperatura-em300-nuevo.jpg)

4) Milesight EM300-TH-868M (Sensor de monitorización ambiental Milesight)

_Certificación IP67 A prueba de agua._  
_Funcion Temperatura y Humedad._  
_Capacidad para 2 baterias._  
_Batería entre 5/10 años de vida._  
_Configuración por NFC_  
_Temperatura operativa -30ºC / +70ºC_  
_Hasta 15km en areas rurales y 2km en zonas urbanas._  

![Sensor Electricidad](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Fotos%20Dispositivos/ARF8190BA-B02.png)

5) Sensor ARF8190BA-B02 (Sensor de corriente eléctrica adeunis)

_Alimentación por bateria._  
_Certificación IP67._  
_Detecta hasta 100A._  
_Temperatura operativa -20ºC/+70ºC_  
_De 0-10V._  

![Dragino Lig16](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Fotos%20Dispositivos/LIG16_10.jpg)

6) Dragino LIG16 (Gateway)

_Compatible con multiples aplicaciones y servidores IoT._  
_Compatible con la red Helium (crypto para compartir red internet)._  
_Compatible con el protocolo MQTT._  
_Punto de acceso inalambrico._  

Requisitos Hardware Máquina Virtual

VCPU: 2 nucleos (4 threads recomendado)
RAM: 6GB minimo (8GB recommendado)
HDD: 50 GB

### 6.2. Herramientas software

1) Ubuntu o Debian.
2) Docker (Para el servidor Chirpstack y la base de datos que este maneja.)
3) Chirpstack.
4) PostgreeSQL.
5) Redis-Server.

Puertos Necesarios a abrir:

-8080 tcp:udp (Chripstack)  
-8000 tcp:udp(interfaz web dragino)  
-1700  udp (bridge Gateway)  
-1880-1900 tcp:udp (MQTT- NodeRed)  
-3000 tcp:udp (grafana)  

### 6.3. Personal

_Para este proyecto, solo se necesita instalar los sensores previamente configurados. Por lo tanto no se necesita nada mas que una persona que configure los dispositivos y los coloque donde se necesite._

### 6.4. Presupuesto

_La mayor parte del presupuesto esta concentrada en el Gateway, tiene que ser lo suficientemente bueno como para poder controlar tantos sensores como se desee:_  

_Materiales:_  

- Dragino Lig 16: 190,59€
- Adeunis Sensor Comfort CO2 Lorawan: 227,29€
- Adeunis Sensor de Corriente 100A Lorawan: 146,39€
- Adeunis Sensor de movimiento: 108,89€
- Adeunis Sensor Temperauta y Humedad: 97,29€
- Milesight Sensor Temperatura y Humedad: 58,99€

_Materiales a tener en cuenta pero que no repercuten sobre el precio:_  

- Servidor/Equipo Ubuntu/Debian (Suministrado por el centro.)

Total Presupuesto: 829,35€
