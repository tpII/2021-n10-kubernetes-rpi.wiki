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