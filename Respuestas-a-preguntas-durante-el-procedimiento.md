## Tabla de direccionamiento
Para comprobar la configuración en la tabla de enrutamiento de cada uno de los enlaces intermedios que establecen la comunicación entre la red SOHO y los servidores remotos se hace uso del comando `show ip route` en la línea de comandos que ofrece Packet Tracer para cada enrutador de la red. Alternativamente se puede hacer uso de un pc o laptop conectado mediante un cable de consola para visualizar la configuración desde estos mismos. A continuación se muestran las tablas de enrutamiento configuradas para cada enrutador en la topología presentada.

### Red SOHO
<img src = 'https://github.com/user-attachments/assets/cc083b8f-5317-41a6-8cd9-4c449eafd6d5' width = "600"> 

Enrutador Red Soho

<img src = 'https://github.com/user-attachments/assets/abd49bf1-9ae1-4e2d-be42-a8abafb7ceb2' width = "600">

Switch SW1

<img src = 'https://github.com/user-attachments/assets/ad60b307-489f-4cb1-bdda-bcef5f1c6e8d' width = "600">

Switch SW2

### Internet

<img src = 'https://github.com/user-attachments/assets/aec9c05f-d5f0-470b-9698-ee3d413049a4' width = "600">
Enrutador isp_net

Enrutador isp_tx
Enrutador isp_bog
<img src = 'https://github.com/user-attachments/assets/15ecab58-5546-4da1-8a30-12c1afe5006d' width = "600">

<img src = 'https://github.com/user-attachments/assets/9f6d847b-5739-4572-bc63-93cf7b2383cd' width = "600">


Enrutador R_servers

## Prueba de vlans

Para comprobar la creación de las vlan solicitadas se hacer uso del comando `show vlan brief` en la CLI de cada switch de la red SOHO. La información mostrada por la línea de comandos muestra a que vlan está asignada cada interfaz de switch. A continuación se muestra el resultado arrojado.

<img src = 'https://github.com/user-attachments/assets/696e9e32-df93-4f84-8674-e9dd3bd38421' width = "500">

Configuración switch SW1_intranet

<img src = 'https://github.com/user-attachments/assets/7374ef93-499f-4071-8d8a-2384cdc14951' width = "500">

Configuración switch SW2_intranet

<img src = 'https://github.com/user-attachments/assets/59e66f49-71a0-4fd3-9f1b-b43a5e121b97' width = "500">

Configuración switch SW3_intranet


## Prueba de funcionamiento

