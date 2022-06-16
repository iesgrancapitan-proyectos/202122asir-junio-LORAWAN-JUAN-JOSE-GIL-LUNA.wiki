# Manual de Configuración de los Dispositivos

_En esta sección vamos a aprender a configurar los dispositivos:_

_De los sensores que disponemos en el departamento, 1 se configura a través de una aplicación por NFC (Milesight) y el resto se configuran todos por el IoT configurator de Adeunis._

---

# 1. Configuración de red Sensores

_Comenzaremos explicando unas cosas:_  

_La mayoría de los sensores tienen parte de configuración de red y otra parte de configuración de las funciones de red. Todos los sensores se conectan por OTAA y la configuración de red es muy parecida._  

![Confort-Red](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort/Screenshot_2.png)

_Para registrar el sensor en cualquier red IoT o servidor IoT es necesario configurar la APP Key que es la contraseña del dispositivo y el EUI que es el identificador:_  

![Confort-Configuracion de red](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort/Screenshot_3.png)

_Otra cosa a controlar es la histeresis, estan los limites o Threshold, y luego esta la hystereis que es como el humbral que tiene que pasar que se desactive la alarma:_  

![Histeresis](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Esquemas/Hysteresis.jpg)

_La mayoria de Sensores se pueden controlar y programar por Terminal:_

![Co2-confort-9](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort%20CO2/Screenshot_9.png)

### 1.1 Confort Adeunis (ARF8275AAF)

_Este sensor sirve para medir tanto temperatura como humedad._
_Luego la parte de configuración del dispositivo en la parte del muestreo:_  

![Confort-Muestreo](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort/Screenshot_4.png)

_Configuración de la alarma de temperatura:_  

![Alarma-temperatura](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort/Screenshot_5.png)

_Configuración de la alarma realitiva de Humedad_  

![Alarma-Humedad-Relativa](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort/Screenshot_7.png)

_Opciones del botón:_  

![Opciones-Botón](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort/Screenshot_8.png)

### 1.2 Confort / CO2 Adeunis (ARF8275AAF)

_Este sensor nos da la opcion de medir tanto CO2, como temperatura y humedad:_  

![Co2-confort](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort%20CO2/Screenshot_1.png)

_Las opciones de red para todos son iguales:_  

![Co2-confort-2](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort%20CO2/Screenshot_2.png)

_En la parte de configuración aplicativa, tenemos las opciones de transmision y el modo de transmisión:_  

![Co2-confort-3](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort%20CO2/Screenshot_3.png)

_En las opciones de temperatura se configuran por decimas de grados centrígados, es decir 300 son 30ºC:_  

![Co2-confort-4](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort%20CO2/Screenshot_4.png)

_Lo mismo pasa con la humedad, aunque esta es en porcentaje:_  

![Co2-confort-5](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort%20CO2/Screenshot_5.png)

_En la parte de CO2 se mide en ppm:_  

![Co2-confort-6](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort%20CO2/Screenshot_6.png)

_El resto son opciones de iluminación y repetición de iluminación:_

![Co2-confort-8](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Configuración%20Dispositivos/Confort%20CO2/Screenshot_8.png)