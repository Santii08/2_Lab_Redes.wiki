
# Montaje de la topología
Se hizo uso del cableado estructurado de la sala de redes para la conexión de dispositivos de red adicionales y dispositivos finales solicitados. la conexión de estos se hizo exclusivamente en el modo físico, absteniéndose del uso del modo lógico para simplificar conexiones, esto con el fin de asemejar el montaje de la topología a una experiencia más apegada a su aplicación en la vida real. 

A la sala de redes se le adicionaron equipos de red como Switches Cisco Serie 2960, Routers Serie 2811 con módulos WIC-2T para conexiones seriales, Wireless LAN Controller (WLC) 3504 y puntos de acceso inalámbrico Lightweight (LAP) 3702i. Los dispositivos finales implementados a la topología variaron entre dispositivos alámbricos y móviles. Estos últimos requirieron el uso de un punto de acceso para la conexión a la red cableada

# Configuración de los dispositivos

Con soporte de las notas de clase revisadas durante la sesiones de clase se hace la configuración básica de los switches y router de la topología montada anteriormente mediante el uso de un pc conectado a los dispositivos con un cable de consola. Posteriormente, para el Subneteo y creación de la vlan planteadas se calculan las nuevas direcciones ip para cada subred, la siguiente tabla describe el ID de cada red, así como su máscara de red y rango de cada vlan. Con cada subred establecida se configuran los switches con las vlan establecidas, haciendo uso de las interfaces de red a conveniencia, Además de tomar una interfaz como enlace troncal para la comunicación entre switches segmentados y configurar el enrutador de la red SOHO como router-on-a-stick para posibilitar la comunicación entre vlan en un mismo switch.

![image](https://github.com/user-attachments/assets/2dd78f3b-a2e4-4232-83a4-897254b8501e)

La asignación de direcciones ip adecuadas para cada dispositivo correspondiente a su subred se realizó mediante un servidor DHCP en la misma red. Este servidor, con una ip estática, contenía _pools_ con direcciones ip acompañadas de la mascara de red y puerta de enlace de cada vlan para ser asignada a cada dispositivo que se conecte a alguna de las 3 subredes presentes. Teniendo en cuenta el método usado para la asignación automática de estas ip, se estableció el protocolo ISP con el fin de anular cualquier bucle que se cree en la topología de switches. En este protocolo se tomó el Switch SW3 como puente raiz por tener el menor root ID.

Con respecto a la comunicación entre redes, viene el tema de enrutamiento. Si bien hacer uso de enrutamiento estático resulta suficiente en esta topología y en este laboratorio, en casos muchos más escalados resultaba inviable, por lo que se configuró enrutamiento dinámico con OSPF en cada router hasta la red de servidores y se configuró el NAT PAT para navegar entre la red pública usando una única ip pública.

La red de servidores se compone de dos servidores, un servidor web y un servidor DNS. El servidor DNS ofrece el servicio de traducir una dirección web a su correspondiente dirección ip, en ella se establece el sitio web jdd.net con una dirección ip 161.130.6.132 correspondiente al servidor web de su misma red. Una de las condiciones de funcionamiento de la topología es que todos los dispositivos de la red SOHO puedan acceder a esta página mediante el navegador web.

Para el uso de dispositivos móviles se configuró el punto de acceso asignándole a la red inalámbrica además de una contraseña. Puesto que los dispositivos conectados a la red inalámbrica pertenecen a distintas vlan se configura el dispositivo controlador de redes inalámbricas (WLC) para segmentar correctamente el trafico hacia esta red.

# Verificación del funcionamiento
Para la verificación de funcionamiento se siguieron las instrucciones dadas por el documento guía comprobando las configuraciones establecidas durante el montaje aplicando comandos TCP/IP. Se realizaron pings entre dispositivos de la misma y distintas VLANs, y se verificó la conectividad con las puertas de enlace, además de que se comprobó que todos los dispositivos pudieran acceder a la página web del servidor configurado, utilizando el DNS para resolver el nombre del dominio. Haciendo uso del modo simulación de Cisco Packet Tracer se hizo un detallado seguimiento de los paquetes que circulaban por la topología para la depuración de errores.

Finalmente, se exportaron las configuraciones de los dispositivos (comandos show running-config) y se generaron archivos de texto con dichas configuraciones.
