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

ping laptop a server (Vlan 55)

<img src = "https://github.com/user-attachments/assets/e4eef025-06bd-47e0-94f3-f90200502ad8" width = "600">

ping pc1 a smartphone (Vlan 20)

<img src = "https://github.com/user-attachments/assets/6d107cfc-16b9-44b8-93d6-5fcd661466ff" width = "600">

ping tablet a pc4 (Vlan 40)


### Ping a dispositivos de diferente vlan
### Ping a puerta de enlace de cada vlan
