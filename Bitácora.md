## Investigación

16 de Agosto: me pase una hora leyendo la documentación de docker en https://docs.docker.com/get-started/. **F.P.**
dbuserpwd
29 de Agosto: Recopilar información sobre docker y kubernetes. **ALC**

> Que es Kubernetes? https://tanzu.vmware.com/developer/guides/kubernetes/what-is-kubernetes/

> Introduccion a Docker Containers en Kubernetes: https://tanzu.vmware.com/developer/guides/kubernetes/what-is-kubernetes/

Escribimos la plantilla de presentación del proyecto y el powerpoint correspondiente.

02 de Septiembre: Información sobre sistemas de Alta Disponibilidad (High Availability). **ALC**

> https://us.sios.com/what-we-do/high-availability/

> https://medium.com/velotio-perspectives/demystifying-high-availability-in-kubernetes-using-kubeadm-3d83ed8c458b

05 de Septiembre: hecho el tutorial oficial de docker: https://docs.docker.com/get-started

Documentación Docker: https://docs.docker.com/get-started/

Iniciando con Docker Containers en Kubernetes: https://tanzu.vmware.com/developer/guides/kubernetes/what-is-kubernetes/

Alta disponibilidad: https://us.sios.com/what-we-do/high-availability/

Alta disponibilidad con Kubernetes: https://medium.com/velotio-perspectives/demystifying-high-availability-in-kubernetes-using-kubeadm-3d83ed8c458b

Tutorial oficial de docker: https://docs.docker.com/get-started


11 de Septmiebre: experimentos con Dockerizando un projecto personal y desplegándolo a Heroku

15 de Septiembre: lectura de los conceptos teóricos de Kubernetes

16 de Septiembre: más conceptos teóricos de Kubernetes.

19 de Septiembre: hecho el tutorial interactivo oficial de Kubernetes

Que es Kubernetes? https://tanzu.vmware.com/developer/guides/kubernetes/what-is-kubernetes/

Documentación oficial de Kubernetes: https://kubernetes.io/docs/home/

29 de Septiembre: Puesta en marcha del sistema

Recibidas las SBC, se procedió a evaluar el estado y los materiales.

El sistema operativo que se utilizará para el proyecto en cada una de las Raspberry Pi será Raspbian 10 (Buster) con kernel Linux version 5.10. Se comprobó utilizando los comandos

```
uname -r
cat /etc/os-release
```
![](https://github.com/tpII/2021-n10-kubernetes-rpi/blob/images/Bitacora_30.9_version_SO.png)

Para no tener que modificar la configuración de Access Point de las Raspberry Pi,
se las conectó mediante cables ethernet a un access point.

El Access Point se encuentra alejado del router, por lo que se lo configuró
para que funcione en modo puente WDS, a fin de brindar conexion a internet
a las Raspberry Pi.

> Modelo del Access Point: TpLink TL-WR741ND v4.22

> Guia de configuracin para [modo WDS Bridge](https://www.tp-link.com/us/support/faq/227/)


Se estableció una IP fija para cada RPi, modificando la configuración del archivo /etc/dhcpcd.conf

```
sudo nano /etc/dhcpcd.conf
```
Dentro del mismo, se agregó al final del archivo:

```
interface eth0
    #reemplazar 'x' por el numero identificador de la CBC
    static ip_address=192.168.0.20x/24
    static routers=192.168.0.1
    static domain_name_servers=192.168.0.1
```

`x` es el número de la RPi, `1` o `2`.

Esta configuración permite que las Raspberry Pi operen via cable ethernet
y sean consistentes al conectarse a cualquier red cuyo router tenga la 
direccion `192.168.0.1`, y las direcciones `192.168.0.201/24` y
`192.168.0.202/24` se encuentren disponibles.

Con la finalidad de ahorrar energia y reducir interferencias, se desactiva las
antenas de WiFi de las Raspberry Pi.

```
sudo rfkill block wifi
```

Si se quiere volver a activarlas:

```
sudo rfkill unblock wifi
```
Por ultimo, se comprovó que ninguna de las RPis se encontrara funcionando en condiciones anormales o que pudiesen afectar su rendimiento
```
vcgencmd get_throttled
```
[Referencia documentación Raspberry Pi](https://www.raspberrypi.org/documentation/computers/os.html#vcgencmd)

Si deseamos interpretar la respuesta, convertimos el valor hexadecimal que devuelve el comando y comparamos bit a bit.
En nuestro caso, la respuesta fue `0x0`, por lo que no se encuentran condiciones anormales.

## Instalación de Docker

A fin de realizar pruebas con contenedores en el sistema antes de comenzar con el uso de un orquestador, instalamos docker y comprobamos su funcionamiento.

Para instalarlo, utilizamos un script recomendado por docker para instalar dicho sistema en casi cualquier distribucion de linux
```
curl -sSL https://get.docker.com/ | sh
```

Agregamos al usuario actual al grupo "docker" para poder utilizar los comandos de docker sin necesidad de ser superusuario

```
sudo usermod -aG docker $USER
```

comprobamos que docker esté corriendo utilizando

Iniciamos el daemon de docker

```
sudo systemctl start docker
```

```
docker version
```

**OPCIONAL**: Aparentemente, al instalar docker se agregó la entrada de que permite iniciar el daemon de docker junto con el resto del sistema. Si esta funcionalidad es necesaria, puede activarse utilizando

```
sudo systemctl enable docker
```

Si se desea desactivar la misma
```
sudo systemclt disable docker
```
Como prueba, iniciamos un contenedor con una imagen de Nginx (un popular webserver).
```
docker container run --rm -p 80:80 nginx
```
* `--rm` indica a docker que debe eliminar el contenedor una vez terminada su ejecucion
* `-p` indica los puertos a exponer y ligar entre la SBC y en la red de contenedores, respectivamente.

Luego, utilizamos un navegador desde cualquier computadora conectada a la misma red que las SBC e insertamos la direccion IP de aquella que hemos configurado con el servidor Nginx.
Debería aparecer un mensaje como el siguiente.

![](https://github.com/tpII/2021-n10-kubernetes-rpi/blob/images/Bitacora_12.10_nginx.png)

Para finalizar el proceso, simplemente pulsamos `ctrl + c`

***

24 de Octubre: se buscó un proyecto semilla para facilitar la configuración inicial de la aplicación de prueba. Despues de probar con varios proyectos públicos encontrados en github, la gran mayoría de los cuales o no incluían una base de datos o no estaban demasiado desactualizados como para funcionar, se terminó optando por el siguiente: https://github.com/rgaino/docker-node-react-mysql-boilerplate

Hecho el git pull, el proyecto se puede levantar usan el compando:

`docker-compose up`

Una vez que se termino de levantar, se corrobora que el contenedor esté corriendo correctamente con el comando:

`docker ps`

Luego, a modo de prueba se procede a crear una nueva tabla en la BD. Para esto se utilizó el programa DBeaver. La conexión a la base de datos local, si no se cambia la configuración del proyecto semilla, se configura de la siguiente manera:

Server Host: localhost
Port: 3306
Database: boilerplate_db
Username: dbuser
Password: dbuserpwd
Driver: MySQL

Se procede a crear una tabla sencilla usando la interfaz gráfica de DBeaver. El código DDL generado es el siguiente:

CREATE TABLE boilerplate_db.Sensores (
	temp DOUBLE NULL,
	id BIGINT UNSIGNED auto_increment NOT NULL,
	CONSTRAINT Sensores_PK PRIMARY KEY (id)
)
ENGINE=InnoDB
DEFAULT CHARSET=latin1
COLLATE=latin1_swedish_ci;

Se persisten los cambios y se corrobora que la base de datos está funcionando correctamente.

***

7 de noviembre:

Se investigaron los framework express y sequelize de javascript para escribir una API REST y manejar los ORM respectivamente.

***

Para las pruebas con el sensor, se decidió ejecutar directamente sobre la placa un script en python para comprobar su funcionamiento.

El sensor utilizado es el DHT11, que es un sensor de temperatura y humedad.
La placa elegida para correr el script es la misma que utilizaremos como worker en el cluster.

https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf

Se trata de un sensor que puede medir temperaturas en un rango de 0ºC a 50ºC con una precision de ±2ºC y humedades en un rango de 20%HR a 90%HR con una precision de ±5%HR. La resolución minima en ambos casos es de 1ºC y 1%HR respectivamente.

HR = Humedad Relativa

En su paquete original, el sensor requiere de una resistencia de pull up de al rededor de 5k en el pin de datos para funcionar. Sin embargo, la version que nosotros poseemos es la de un modulo que ya cuenta con dicha resistencia, mas un capacitor de desacople ubicado en el pin de alimentación para prevenir fallas por cambios bruzcos en la alimentación (filtro pasa-bajos).

http://tutorialesdeelectronicabasica.blogspot.com/2021/03/que-es-el-condensador-de.html

Para conectarlo, se utilizaron los pines 4 (5V PWR) y 6 (GND) para alimentación, y 5 (GPIO 3) para la transmision de datos.
A su vez, fue necesario instalar los paquetes python3-pip y python3-dev para utilzar el modulo.

El programa de prueba consiste en un simple script que lee los datos del sensor y los muestra por consola. Se realizan lecturas cada 5 segundos.
Un detalle que fue descubierto es que dicho sensor es propenso a fallas al leer, sin importar del tiempo de espera entre lecturas. Por lo tanto, se utilizó una funcion especial de la libreria de Adafruit, la cual realiza 15 lecturas sucesivas en intervalos de 2 segundos hasta obtener una lectura valida. Esto reduce la probabilidad de obtener una lectura erronea.

https://learn.adafruit.com/dht-humidity-sensing-on-raspberry-pi-with-gdocs-logging/python-setup

las librerias necesarias para la ejecucion del script son Adafruit_DHT y time. Raspbian, por defecto, no trae instalado el manejador de paquetes de python, pip. Por lo tanto, se recomienda proceder con los siguientes comandos antes de correr el script.

    sudo apt-get install python3-dev python3-pip
    sudo python3 -m pip install --upgrade pip setuptools wheel
    sudo pip3 install Adafruit_DHT

El programa de prueva consiste en el siguiente script:

```python

import Adafruit_DHT
import time

DATA_PIN = 3
SENSOR = Adafruit_DHT.DHT11

while True:

    humidity, temperature = Adafruit_DHT.read_retry(SENSOR, DATA_PIN)

    if ((temperature != None)) and ((humidity != None)):
        print("Temperatura={0:0.1f}ºC | Humedad={1:0.1f}%HR".format(temperature, humidity))
    else:
        print("Falla de lectura. Reintentando...")

    time.sleep(5)

```

El mismo se encuentra dentro del archivo dht11_sensor_test.py, dentro del directorio dht11_sensor. Si se decea probarlo, copiar el script dentro de la Raspberry Pi que posea el sensor conectado y simplemente correr el mismo dentro del directorio donde se encuentre guardado mediante el comando:

    python3 dht11_sensor_test.py

***

## Preparativos para el cluster con K3s

Enabling cgroups for Raspbian Busterhttps://rancher.com/docs/k3s/latest/en/installation/installation-requirements/

Enabling cgroups for Raspbian Buster & Enabling legacy iptables on Raspbian Buster: https://rancher.com/docs/k3s/latest/en/advanced/

K3s necesita tener activado algo llamado *cgroup* para poder ejecutar los contenedores. Raspbian buster tiene dicha caracteristica desactivada por defecto. Para habilitarla:

modificar el archivo /boot/cmdline.txt

    sudo nano /boot/cmdline.txt

agregar al final

    cgroup_memory=1 cgroup_enable=memory

Para operar, todo debe realizarse siendo root desde este punto

    sudo su -

K3s necesita ademas utilizar algo llamado Legacy IP Tables. Raspbian buster utiliza por defecto nftables, por lo que debemos configurarlo para utilizar legacy iptables

    sudo iptables -F
    sudo update-alternatives --set iptables /usr/sbin/iptables-legacy
    sudo update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy

reiniciamos el sistema

    sudo reboot

## Instalación de K3s en el nodo maestro

Una vez realizados los preparativos, instalamos K3s en modo superusuario

Tener en cuenta que K3s usa por default a containerd como el Container Runtime. A fin de simplificar la guia, pasaremos a utilizar containerd.

el siguiente comando se encarga de descargar un script provisto por Rancher (los creadores de K3s), el cual se encargará de realizar la instalación

A su vez, rancher recomienda una herramienta Rancher, que facilita el manejo de distintas plataformas de Kubernetes. Aunque no es necesaria para nuestro caso, dejaremos la instalación de K3s lista en caso de que decidamos probarla, ya que según rancher, no causará problemas en caso de dejarse activada.



https://rancher.com/docs/k3s/latest/en/quick-start/
https://rancher.com/docs/rancher/v2.5/en/cluster-provisioning/registered-clusters/

    sudo su -

    curl -sfL https://get.k3s.io | sh -s - --write-kubeconfig-mode 644

Una vez finalizada la instalación, debido a que la capacidad de las SBC es bastante limitada y que un orquestador de Kubernetes es algo pesado, es recomendable volver a reiniciar el sistema para finalizar cualquier proceso que no sea necesario.

![](https://github.com/tpII/2021-n10-kubernetes-rpi/blob/kubernetes_instalation/Images/1_Instalacion_k3s_master.png)

A diferencia de antes,esperar algunos minutos hasta que la actividad del cpu baje antes de operar sobre el sistema. (se recomienda utilizar htop para monitorear la actividad)

Luego de unos minutos, comprobamos el estado del sistema utilizando haciendo que liste los nodos que tiene conectados. En este caso, solo se listará a si mismo, ya que no hay otros nodos.

    sudo su -

    kubectl get nodes

![](https://github.com/tpII/2021-n10-kubernetes-rpi/blob/kubernetes_instalation/Images/2_Prueva_k3s_master.png)

## Instalacion de K3s en nodos worker

Es necesario realizar los mismos preparativos que para el nodo maestro, pero la instalación cambia un poco.

Para instalar K3s en un nodo trabajador, debemos tener la direccion ip y el token de autenticación del nodo maestro.

La dirección ip ya la conocemos por haberla seteado antes. de todas formas, si no se la conoce, puede encontrarse utilizando el comando

    ipfconfig -a | grep -A 7 "eht0"

Utilizamos eth0 porque es la interfaz que configuramos inicialmente

El Token de autenticación puede encontrarse en el archivo /var/lib/rancher/k3s/server/node-token, por lo que simplemente hacemos un cat para verlo y copiarlo.

    cat /var/lib/rancher/k3s/server/node-token

Teniendo la dirección ip y el token, iniciamos una sesion mediante ssh con uno de los nodos trabajadores. En la instalación, seteamos dichos parametros mediante las variables de entorno K3S_URL y K3S_TOKEN
Es importante mensionar que para que K3s funcione, cada nodo debe tener un hostname diferente. En nuestro caso, todos los nodos tienen por nombre 'raspberry', por lo que para cambiarlo, editamos tambien la variable de ambiente correspondiente al nobmre del nodo, K3S_NODE_NAME.

    sudo su -

    curl -sfL https://get.k3s.io | K3S_URL=https://[ip_del_nodo_maestro]:6443 K3S_TOKEN=[token_del_nodo_maestro] K3S_NODE_NAME="[nombre_del_nuevo_nodo]" sh -

En nuestro caso, utilizamos la configuración:

    sudo su

    curl -sfL https://get.k3s.io | K3S_URL=https://192.168.0.201:6443 K3S_TOKEN=K1001dec79df9dfa648fe3633367dc8cdfd182bb7260444e40ebafa9fbcf5950320::server:a2aa8e621c89ee0bbd309b3d11c191d0 K3S_NODE_NAME="worker1" sh -

![](https://github.com/tpII/2021-n10-kubernetes-rpi/blob/kubernetes_instalation/Images/4_Instalacion_k3s_worker.png)

## Corriendo el script en un contenedor

Para utilizar dicho script con docker, primero debemos crear una imagen. Y antes de ello, debemos crear un dockerfile para especificar como crearla.

Tambien hay que tener en cuenta que, como el script debe correrse en una raspberry pi, y la imagen va a tener un SO para una arquitectura ARM como es la de nuestra SBC, lo mas eficiente es crear directamente la imagen desde la raspberry pi.

Primero, creamos dentro del mismo directorio donde se encuentra el script.

    touch dockerfile

utilizamos nano para poder editar el archivo.

    nano dockerfile

Y en el mismo colocamos.

```dockerfile
FROM arm32v7/python:3.7.12-buster

COPY dht11_sensor_test.py ./

RUN apt-get update && apt-get install -y python3-pip rpi-gpio

RUN python3 -m pip install --upgrade pip setuptools wheel

RUN pip3 install Adafruit_DHT

CMD [ "python 3", "DHT11_sensor_test.py" ]


```

Corriendo pruebas, nos dimos cuenta que, para funcionar en contenedores de forma adecuada, debemos hacerle una pequeña modificacion a nuestro script.
El mismo funciona, sin embargo, dentro del contenedor, los mensajes de print no se muestran hasta detener el script. Esto se debe a como maneja python los buffers de salida. Por lo tanto, debemos agregar el parametro "flush=True" al print, para que funcione de forma correcta.

El script quedaría asi:

```python
import Adafruit_DHT
import time

DATA_PIN = 3
SENSOR = Adafruit_DHT.DHT11

for i in range(0, 10):

    humidity, temperature = Adafruit_DHT.read_retry(SENSOR, DATA_PIN)

    if ((temperature != None)) and ((humidity != None)):
        print("Temperatura={0:0.1f}ºC | Humedad={1:0.1f}%HR".format(temperature, humidity, flush=True))
    else:
        print("Falla de lectura. Reintentando...", flush=True)

    time.sleep(5)
```

Una vez creado nuestro dockerfile y modificado el script, podemos crear la imagen.

    docker build -t rpi_dht11_sensor:v1 .

Creada la imagen, procedemos a probarla dentro de un contenedor.

    docker container run --rm --privileged rpi_dht11_sensor:v1

Notece el parametro `--privileged` para que el contenedor pueda acceder a los dispositivos de la raspberry pi. Esto es necesario para poder utilizar los pines GPIO. De todas fomras, no es recomendable utilizar este parametro en un contenedor de forma general.

## Pagia web del sensor con Flask

Teniendo nuestro sensor funcionando, procedemos a crear una pagina web que muestre los datos del sensor. Para ello, utilizaremos la librería Flask.

    pip3 install Flask

Luego, aplicamos algunas modificaciónes a nuestro script para que sea ejecutable como una aplicación web.

    nano dht11_sensor_test.py

```python
# import the Flask class from the flask module
from flask import Flask, render_template
import Adafruit_DHT

DATA_PIN = 3
SENSOR = Adafruit_DHT.DHT11

# create the application object
app = Flask(__name__)

# use decorators to link the function to a url
@app.route('/')
def home():
    humidity, temperature = Adafruit_DHT.read_retry(SENSOR, DATA_PIN)

    if ((temperature != None)) and ((humidity != None)):
        return("Temperatura={0:0.1f}ºC | Humedad={1:0.1f}%HR".format(temperature, humidity))
    else:
        return("Falla de lectura. Reintentando...")

@app.route('/welcome')
def welcome():
    return render_template('welcome.html')  # render a template

# start the server with the 'run()' method
if __name__ == '__main__':
    port = int(os.environ.get("PORT", 5000))
    app.run(debug=True, host='0.0.0.0', port=port)
```

Luego simplemente corremos el script.

    python3 dht11_sensor_test.py

Nos dirigimos a un navegador web y colocamos la dirección de nuestra pagina web.

    {ip_nodo_host}:5000

![](https://github.com/tpII/2021-n10-kubernetes-rpi/blob/flask_test/Images/Screenshot%20from%202021-12-05%2019-38-59.png?raw=true)



