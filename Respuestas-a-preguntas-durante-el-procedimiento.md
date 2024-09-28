## Tabla de direccionamiento
Para comprobar la configuración en la tabla de enrutamiento de cada uno de los enlaces intermedios que establecen la comunicación entre la red SOHO y los servidores remotos se hace uso del comando `show ip route` en la línea de comandos que ofrece Packet Tracer para cada enrutador de la red. Alternativamente se puede hacer uso de un pc o laptop conectado mediante un cable de consola para visualizar la configuración desde estos mismos. A continuación se muestran las tablas de enrutamiento configuradas para cada enrutador en la topología presentada.

![Tabla de direccionamiento red Soho](https://github.com/user-attachments/assets/e2b29c1d-c30b-4c4c-b8ee-6bee054f1cc1 | width = 500)

Red soho

![Tabla de direccionamiento isp_bog](https://github.com/user-attachments/assets/5039ab90-3060-40d7-9b3e-6fef8c7009e9)

Enrutador isp_bog

![Tabla de direccionamiento isp_net](https://github.com/user-attachments/assets/065f9da5-8f4b-4b27-baa4-f2c2d908e346)

Enrutador isp_net

![Tabla de direccionamiento isp_tx](https://github.com/user-attachments/assets/3a72f1b0-e809-41e6-b248-302e8e62dd23)

Enrutador isp_tx

![Tabla de direccionamiento R_servers](https://github.com/user-attachments/assets/3209559e-3a1a-4646-a4b5-6816bbcaf093)

Enrutador R_servers

## Prueba de vlans

Para comprobar la creación de las vlan solicitadas se hacer uso del comando `show vlan brief` en la CLI de cada switch de la red SOHO. La información mostrada por la línea de comandos muestra a que vlan está asignada cada interfaz de switch. A continuación se muestra el resultado arrojado.

![Switch 1](https://github.com/user-attachments/assets/696e9e32-df93-4f84-8674-e9dd3bd38421)

Configuración switch SW1_intranet

![switch 2](https://github.com/user-attachments/assets/7374ef93-499f-4071-8d8a-2384cdc14951)

Configuración switch SW2_intranet

![switch 3](https://github.com/user-attachments/assets/59e66f49-71a0-4fd3-9f1b-b43a5e121b97)

Configuración switch SW3_intranet


## Prueba de funcionamiento

