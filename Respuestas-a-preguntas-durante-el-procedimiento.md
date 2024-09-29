A continuación se presentan las respuestas a las preguntas plateadas durante el procedimiento, así como las capturas de las comprobaciones de configuraciones y conectividad solicitadas.

## Tabla de direccionamiento
Para comprobar las direcciones ip asignadas a cada dispositivo de red se hace uso del comando ´show ip interface brief´ en el modo privilegiado en cada dispositivo de red

### Red SOHO
<img src = 'https://github.com/user-attachments/assets/cc083b8f-5317-41a6-8cd9-4c449eafd6d5' width = "600"> 

Enrutador Red Soho

<img src = 'https://github.com/user-attachments/assets/abd49bf1-9ae1-4e2d-be42-a8abafb7ceb2' width = "600">

Switch SW1

<img src = 'https://github.com/user-attachments/assets/ad60b307-489f-4cb1-bdda-bcef5f1c6e8d' width = "600">

Switch SW2

### Internet

<img src = 'https://github.com/user-attachments/assets/9ee6a6d6-b7d6-4988-8c69-738bf7daba5a' width = "600">

Enrutador isp_bog

<img src = 'https://github.com/user-attachments/assets/2bfec862-5212-449d-a62d-9f72e195e5d5' width = "600">

Enrutador isp_net

<img src = 'https://github.com/user-attachments/assets/8129262a-fa62-4469-8be2-ca48c93eecd2' width = "600">

Enrutador isp_tx 

### Red de servidores

<img src = "https://github.com/user-attachments/assets/9c01d7c8-e4be-47a3-812d-fb30bf7363fd" width = "600">

Enrutador R_servers

<img src = "https://github.com/user-attachments/assets/e2a89066-4c91-4376-9a46-9a61fd43d071" width = "600">

Switch Sw_dmz


## Prueba de vlans

Para comprobar la creación de las vlan solicitadas se hacer uso del comando `show vlan brief` en la CLI de cada switch de la red SOHO. La información mostrada por la línea de comandos muestra a que vlan está asignada cada interfaz de switch. A continuación se muestra el resultado arrojado.

<img src = 'https://github.com/user-attachments/assets/696e9e32-df93-4f84-8674-e9dd3bd38421' width = "500">

Configuración switch SW1_intranet

<img src = 'https://github.com/user-attachments/assets/7374ef93-499f-4071-8d8a-2384cdc14951' width = "500">

Configuración switch SW2_intranet

<img src = 'https://github.com/user-attachments/assets/59e66f49-71a0-4fd3-9f1b-b43a5e121b97' width = "500">

Configuración switch SW3_intranet


## Conectividad

Para comprobar la conectividad entre dispositivos se hace uso del comando `ping` seguido de la dirección ipv4 de otro dispositivo a comprobar, se hace uso de este comando para comprobar la conectividad entre pares de la misma subred, de distinta subred y con la puerta de enlace de cada vlan. A continuación se muestra la verificación realizada para los 3 casos.

### Ping a dispositivos de una misma vlan

<img src = "https://github.com/user-attachments/assets/15e50c68-0392-478c-b8d6-e3099bcedf48" width = "600">

Ping laptop a server (Vlan 55)

<img src = "https://github.com/user-attachments/assets/e4eef025-06bd-47e0-94f3-f90200502ad8" width = "600">

Ping pc1 a smartphone (Vlan 20)

<img src = "https://github.com/user-attachments/assets/6d107cfc-16b9-44b8-93d6-5fcd661466ff" width = "600">

Ping tablet a pc4 (Vlan 40)


### Ping a dispositivos de diferente vlan
Para comprobar la conectividad entre pares de distinta vlan se hace entre dispositivos móviles y dispositivos conectados a la red cableada

<img src = "https://github.com/user-attachments/assets/7ca97fb3-7b90-467c-8063-e0028a4103bb" width = "600">

Ping desde Pc1 (vlan 20) a Tablet (vlan 40)

<img src = "https://github.com/user-attachments/assets/7c84bf06-81c3-479d-9369-02b38b972084" width = "600">

Ping desde Pc2 (vlan 40) a printer0 (vlan 55)

<img src = "https://github.com/user-attachments/assets/f797e21a-b243-4ebb-9190-6c32274b4d1b" width = "600">

Ping desde Laptop (vlan 55) a Pc1 (vlan 20)


De esta forma se verifica la comunicación entre dispositivos de distinta subred. El funcionamiento se debe a que el router se ha configurado como router-on-a-stick. Esta configuración permite establecer comunicación entre vlans solamente con un router y un switch. Se utiliza un solo puerto Ethernet del router para controlar el tráfico de distintas vlan haciendo uso de subinterfaces


### Ping a puerta de enlace de cada vlan

<img src = "https://github.com/user-attachments/assets/95cf7634-0b85-4ea9-b768-6c2ac9f66f5b" width = "600">

Ping a Puerta de enlace (vlan 20) desde Pc1

<img src = "https://github.com/user-attachments/assets/cba89b86-9cca-40ce-8cb4-b2d1c9f2bf7a" width = "600">

Ping a Puerta de enlace (vlan 40) desde Pc4

<img src = "https://github.com/user-attachments/assets/dd8e8be5-1f62-45f5-a7a3-9db2cc51c2fe" width = "600">

Ping a Puerta de enlace (vlan 20) desde Smartphone

<img src = "https://github.com/user-attachments/assets/137bf7b4-e2d6-49d4-832e-92fe12b99321" width = "600">

Ping a Puerta de enlace (vlan 40) desde Tablet

<img src = "https://github.com/user-attachments/assets/10855d3e-66e3-4188-ad17-88c4768fa61a" width = "600">

Ping a Puerta de enlace (vlan 55) desde Pc1

De esta forma, se comprueba la conectividad de los dispositivos a la puerta de enlace de respectiva subred. Esto funciona gracias a que desde el servidor DHCP no solo le asigna una dirección IP de la subred a la que se conecte, sino también le proporciona la puerta de enlace respectiva.


## Protocolo STP
Para obtener información acerca de protocolo Spanning-tree se hace uso del comando ´show spanning-tree´ en modo privilegiado desde el CLI de un switch. Para saber que switch de la topología es el puente raíz se debe ubicar una línea que diga ´This bridge is the root´, ademas, esto se comprueba si el switch tiene el root ID más bajo de los demás.

![stp](https://github.com/user-attachments/assets/d4ef621c-00e3-457e-8a3a-c8ee35908a7e)


## Telnet

Para hacer telnet desde un PC hacia el router y los switch se hace uso del comando ´telnet´ seguido de la dirección ip de alguna interfaz conectada del dispositivo de red. A continuación se muestra la verificación del funcionamiento de esta herramienta desde un Pc arbitrario.

<img src = "https://github.com/user-attachments/assets/862d537e-c7ac-4945-b416-86f27dae7d4d" width = "600">

Telnet en R_soho

<img src = "https://github.com/user-attachments/assets/8771a1ba-2b2d-46eb-b432-aba94bf8169e" width = "600">

Telnet en Sw1

<img src = "https://github.com/user-attachments/assets/b5e6a4fb-cf55-4028-b701-61cf573c95a8" width = "600">

Telnet en sw2

<img src = "https://github.com/user-attachments/assets/e677f644-8db4-47b5-b55c-c6d59f170e87" width = "600">

Telnet en sw3


## Interfaces de red
Para el enrutamiento dinámico se hizo uso de OSPF aplicado a las interfaces de los enrutadores que conectan con las redes soho con la red de servidores mediante internet


<img src = "https://github.com/user-attachments/assets/a5f915db-d3f2-4170-b0f0-111a2f112a25" width = "500">

isp_tx

<img src = "https://github.com/user-attachments/assets/ccb5d93d-e846-4e0c-a68a-b3e06a3ba886" width = "500">

R_servers

<img src = "https://github.com/user-attachments/assets/9b12d9a6-442d-4757-9fb8-acabe5a8fa95" width = "500">

red soho

<img src = "https://github.com/user-attachments/assets/3b1aeeea-4905-40f4-94d4-18800a692c86" width = "500">

isp_bog

<img src = "https://github.com/user-attachments/assets/815f14c4-d814-4264-ba97-7bb5d6c2dbe8" width = "500">

isp_net



## Servicio web
Para comprobar el funcionamiento del servicio web se hace uso del navegador web incluido en todos los dispositivos cliente.

<img src = "https://github.com/user-attachments/assets/16d2c57e-fba3-4d94-b7e8-87128abe51f9" width = "400">

Tablet

<img src = "https://github.com/user-attachments/assets/2771cdcc-e627-48a0-8f7f-b9afc35b73d7" width = "400">

Laptop

<img src = "https://github.com/user-attachments/assets/53763869-47d1-4c55-8528-aa6c797e6995" width = "400">

Pc1

<img src = "https://github.com/user-attachments/assets/fc5d0e1e-3e3a-425e-acbe-476e7e246fe6" width = "400">

Pc2

<img src = "https://github.com/user-attachments/assets/c9ed19ea-2eb0-4dd9-a487-01530a2ab36d" width = "400">

Pc3

<img src = "https://github.com/user-attachments/assets/d09f09be-c032-4576-8599-76af33f1ccbd" width = "400">

Pc4

<img src = "https://github.com/user-attachments/assets/266aad5d-f0e1-475b-bc98-247cfcf6333c" width = "400">

Smartphone



