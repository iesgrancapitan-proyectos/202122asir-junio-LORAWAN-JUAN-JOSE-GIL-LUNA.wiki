# Requisitos antes de la implentación

_Una máquina virtual o servidor con Ubuntu/Debian Server instalado y actualizado. Los recursos virtuales necesarios para el proyecto son 2 nucleos (recomendados 4), 6 GB ram (8Gb recomendados), 50Gb HDD._

## 1. Preparar el sistema y nos descargamos los programas necesarios
_En una instalación de Ubuntu o Debian realizaremos los siguientes pasos:_

### 1.2 Actualizamos el sistema
_sudo apt update & upgrade_  
![Actualización-del-sistema](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue1.png)

### 1.3 Instalamos las dependencias necesarias:
_sudo apt install apt-transport-https ca-certificates curl software-properties-common_

### 1.4 Añadimos las claves del repositorio de docker:
_curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -_

### 1.5 Agregamos el repositorio de docker al APT:
_sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"_

### 1.6 Actualizamos apt:
_sudo apt update_

### 1.7 Comprobamos que el repositorio es correcto:
_apt-cache policy docker-ce_

### 1.8 Instalamos docker comunity edition y docker-compose:
_sudo apt install docker-ce docker-compose_

![Preparando-el-sistema](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue2.png)

### 1.9 Comprobamos las versiones de docker y docker-compose:
_docker --version_  
_docker-compose --version_  
![Preparando-versiones-docker&compose](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue3.png)

## 2. Iniciamos la instalación del servidor Chirpstack:
_Para iniciar la instalación, deberemos clonar el repositorio de chirpstack para docker-compose en la carpeta que nosotros queramos. Para ello, necesitamos git:_    
_sudo apt install git_

### 2.1 Clonación repositorio chirpstack:
_git clone https://github.com/brocaar/chirpstack-docker.git_

### 2.2 Accedemos a la carpeta de chirpstack-docker:
_cd chirpstack-docker_   

![Clonando-repositorio-chirpstack](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue4.png)

_Si requerimos de configurar puertos, tenemos opción de modificarlos en el docker-compose.yml_  

![Comprobando-yml](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue5.png)

### 2.3 Lanzamos el contenedor de docker:
_sudo docker-compose up_

![Lanzando-docker](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue7.png)

_Una vez que ya nos aparezcan todos los contenedores en done, chirpstark comenzara a ejecutarse:_  
![Chirpstack-arrancando](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue9.png)

### 2.4 Comprobamos que podemos acceder a la interfaz:
_Accedemos a nuestra ip del servidor a trabes del puerto 8080. El usuario y contraseña por defecto son admin y admin_

![Chirpstack-login](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue10.png)

## 3. Configuramos el gateway para que se conecte al servidor IoT:

_Para ello deberemos acceder a la interfaz del gateway, ya sea a traves de su red wifi, que en principio la contraseña default es "dragino+dragino". El usuario para la interfaz es root y la contraseña dragino._

![Dragino-pantalla-principal](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue14.png)

### 3.1 Configuramos la red Lora:

_Según Lora Alliance, la frecuencia de la red Lora en europa es de 863 a 870 mhz (por el tema de la venta del espectro radiofónico). Solo tendremos que selecionar EU868 y darle a Guardar y aplicar._

![Dragino-configuracion-lora](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue15.png)

### 3.2 Configuramos la red:
_Configuramos la red cableada por DHCP y la red lan la configuramos como queramos:

![Red-LAN-Configuracion](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue16.png)

_Nota: Se necesitan los puertos 1700 para el Servidor IoT, permisividad de ICMP y el puerto 8080 para el servidor chirpstack.Dragino usa el puerto 8000_
### 3.3 Configuramos la red inalámbrica:
_Si deseamos cambiar la red wifi, tan solo nos metemos en la configuración wifi y tenemos todas las opciones que nos da:_

![Red-Wifi-Configuracion](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue17.png)

### 3.3 Configuramos la red IoT:
_Tenemos que espeficiar cual es nuestro servidor IoT:_
![Red-IoT-Configuracion](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue18.png)

## 4. Configuramos el servidor IoT:
_Podemos crear nuestra propia organización dentro del Servidor, por si por ejemplo tenemos mas de una:_

![Creando-la-organización](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue19.png)

### 4.1 Creamos la red Iot:
_Para ello, accedemos a Network-Servers, escribimos un nombre y usamos el nombre de chirpstack-network-server:8000 porque lo ejecutamos en localhost:_  

![Creando-la-red-Iot](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue12.png)

### 4.2 Creamos los perfiles del Gateway:
_Creamos los perfiles del Gateway. Los canales del gateway para Europa son los 3 primeros, es decir 0,1,2:_  
![Creando-la-red-Iot](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue13.png)

_Esta información la podemos encontrar en el documento del siguiente enlace:_
https://lora-alliance.org/resource_hub/rp2-1-0-3-lorawan-regional-parameters/

### 4.3 Perfiles de servicios:
_Creamos los perfiles de servicio:_  
![Creando-perfiles-servicio](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue20.png)

_Deberiamos una vez echo esto, ver en la pestaña de gateway en los datos que ya se ha conectado nuestro gateway:_

![Gateway-Connectado](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue21.png)

### 4.4 Perfiles de dispositivos:
_Creamos los perfiles d elos dispositivos. Esta información suele aparecer en la pagina del fabricante del sensor. Necesitamos crear un perfil de dispositivo por sensor:_

![Perfiles-Dispositivos](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue23.png)

_Nota: Importante activar el Join OTAA:_

![Join-otaa](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue26.png)


### 4.5 Decoder:
_El fabricante da un coódigo decodificador para descofidicar la información que nos llega sobre el dispositivo. Solo tenemos que escribir Custom JavaScripr codec functions y pegar el codigo del fabricante:_

![Decoder-Dispositivo](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue25.png)

### 4.6 Configuración del sensor:
_Creamos la aplicación para el sensor:_  

![Configurando-aplicacion](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue27.png)

### 4.7 Creamos el sensor:
_Le damos al boton de añadir dispositivo:_  

![Creación-del-sensor](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue28.png)

### 4.8 Configuramos los parámetros del sensor que vamos a conectar:

_Esta información se vera mas a fondo en la configuración de los dispositivos:_

![Configurando-dispositivo](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue29.png)

### 4.9 Ya se pueden visualizar los resultados:

_Una vez que termines de configuar, en los sensores en DATA, podremos ver la representación de los datos de los sensores:_

![Mostrando-los-resultados](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue30.png)

_También podemos ver desde el gateway que todo funciona correctamente:_  

![Mostrando-los-resultados](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Dragino_Configurado.png)

_Adicional: Podemos ver los resultados en directo si configuramos mosquito:_

![Mosquito-datos](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue31.png)  

![Mosquito-datos](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue32.png)  

![Mosquito-datos](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue33.png)

_Existen multitud de integraciones como mejora a futuro del proyecto:_

![Integraciones](https://github.com/iesgrancapitan-proyectos/202122asir-junio-LORAWAN-JUAN-JOSE-GIL-LUNA/blob/main/Capturas/Capturas/Capturas%20despliegue/Despliegue34.png)