16 de Agosto: me pase una hora leyendo la documentación de docker en https://docs.docker.com/get-started/. **F.P.**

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

'x' es el número de la RPi, 1 o 2.

Esta configuración permite que las Raspberry Pi operen via cable ethernet
y sean consistentes al conectarse a cualquier red cuyo router tenga la 
direccion 192.168.0.1, y las direcciones 192.168.0.201/24 y
192.168.0.202/24 se encuentren disponibles.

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
