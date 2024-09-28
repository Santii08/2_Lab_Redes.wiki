Aqui va Resultados de Configuración y verificación del funcionamiento de la topología

Teniendo en cuenta que nuestro grupo es el numero 4, nuestras configuraciones de IP serian: 

IP RED SOHO

![image](https://github.com/user-attachments/assets/7f463506-81d2-469e-a811-4e444fc21d13)

IP PUBLICA ENTRE RED SOHO Y ISP_BOG

![image](https://github.com/user-attachments/assets/6e8128af-dfda-4f29-85cb-54cf01dd7208)

IP INTERNET

![image](https://github.com/user-attachments/assets/2226cb40-aeca-4ba4-9ef8-fa0fa7795d83)

IP SERVER

![image](https://github.com/user-attachments/assets/b79299af-d179-4e43-9986-7ade7bfd0d8e)


## RED SOHO

Realizamos el estudio correspondiente para el Subneteo, teniendo en cuenta las especificaciones por cada VLAN, las VLAN 20 Y 40 requieren 1022 clientes cada una, mientras que las VLAN 55 y 99 requieren tan solo 254 clientes cada una, por lo tanto obtuvimos la siguiente tabla después de realizar los debidos procedimientos.

![Imagen de WhatsApp 2024-09-28 a las 16 09 10_445111dc](https://github.com/user-attachments/assets/01eb0ca9-05d3-4e94-935b-4028348880ac)

Configuramos cada puerto respectivo del switch con la VLAN correspondiente indicada, las cuales eran

![image](https://github.com/user-attachments/assets/cdb1cc58-5ee9-45eb-b1d8-22984dfbcc5e)

### VLAN 20

PC1

![image](https://github.com/user-attachments/assets/c85d0ca1-ca59-4b93-9378-4610b6ab904e)

PC3

![image](https://github.com/user-attachments/assets/08d18cec-b43a-4e4e-9a8b-d29ce90cd5b3)

SmartPhone

![image](https://github.com/user-attachments/assets/c4806b69-9d73-4080-9e65-7141111b7219)

Y podemos evidenciar que los dispositivos anteriores se encuentran correctamente en la VLAN 20 que va desde el rango 172.20.0.0 hasta 172.20.3.255.

### VLAN 40

PC2

![image](https://github.com/user-attachments/assets/792fa145-14bc-4c45-979d-7cade0d9d4a9)

PC4

![image](https://github.com/user-attachments/assets/ca58aae4-01a5-4ac2-af52-143437ea2642)

Tablet

![image](https://github.com/user-attachments/assets/6eb0052e-5d4c-450d-8b85-b1f608d1beec)

Y podemos evidenciar que los dispositivos anteriores se encuentran correctamente en la VLAN 40 que va desde el rango 172.20.4.0 hasta 172.20.7.255.

### VLAN 55

Server

![image](https://github.com/user-attachments/assets/fa543219-a061-4dd4-aa9a-1cbd2d88acfc)

Printer

![image](https://github.com/user-attachments/assets/5afc0454-06b5-4c90-b9f9-c02748ce1e37)

![image](https://github.com/user-attachments/assets/a27d054a-6cd4-4d5d-9987-29a570de5e60)

Laptop

![image](https://github.com/user-attachments/assets/b5ece467-62c8-4033-bf9b-b9153069773f)

Y podemos evidenciar que los dispositivos anteriores se encuentran correctamente en la VLAN 55 que va desde el rango 172.20.8.0 hasta 172.20.8.255, y aunque las impresoras no tengan una IP, su default Gateway es respectivamente el de la VLAN 55.

### VLAN 99

Y aunque la VLAN 99 no se ve de una manera tan especifica como las anteriores, es tan importante como ellas, esta VLAN es nativa, que se utiliza en los enlaces troncales, los cuales permiten el trafico de múltiples VLANs atreves de una sola conexión física entre switches, routers o access points. Por ejemplo en en el switch 2 podemos ver como la VLAN 99 se encarga de este enlace troncal

![image](https://github.com/user-attachments/assets/36310437-5b9b-4b48-a874-78f939fa1325)

## INTERNET

La conexion entre la Red SOHO e ISP_BOG esta dada de la siguiente forma, teniendo en cuenta que a cada uno de nuestros routers le agregamos el modulo WIC-2T para conexiones seriales.

![image](https://github.com/user-attachments/assets/59f28e8c-9310-4498-8b7f-cdb5b3b00ae6)

Usaremos la IP publica a continuación.

![image](https://github.com/user-attachments/assets/8c5d23c9-e3d0-4a9a-8727-6655358bb628)

Por lo tanto configuramos esta IP publica en la salida serial de el router de la RED SOHO conectada a ISP_BOG

![image](https://github.com/user-attachments/assets/5efb2115-2331-4f07-974a-10ecf0e55b9b)

Entre el especio de Internet, haremos lo mismo, cada router tendrá configurado cierta dirección dependiendo de su conexión serial, en este caso ISP_BOG tendrá por un lado la IP publica del router de la RED SOHO y por otro lado el siguiente router ISP_NET que tendrá configurado la IP del espacio de internet.

![image](https://github.com/user-attachments/assets/c9f4ddb0-b281-4838-90a1-88953586b1ae)

Lo cual se ve evidenciado en su configuración
![image](https://github.com/user-attachments/assets/c8b8837a-c686-4a04-bb19-b66e4274018e)

Si nos fijamos en la conexión serial 0/3/0 se encuentra la IP publica de la RED SOHO, mientras que en la conexión serial 0/3/1 se encuentra la IP correspondiente a la zona de Internet

En el siguiente Router veremos la misma configuración, cada conexión serial tendrá una dirección IP, la diferencia es que este al tener sus dispositivos a los que se conecta dentro de la zona de internet, tendrá IPS correspondientes a las de esta zona por ambas conexiones seriales.

![image](https://github.com/user-attachments/assets/f1a795b8-87db-46ff-aa6b-eabb509f24a5)

![image](https://github.com/user-attachments/assets/a7881295-1598-4d32-b13f-07efd0e30324)

El ultimo Router dentro de la zona de Internet esta conectado con el Router de la zona de Servers, por lo tanto tendrá dos direcciones IP configuradas en sus terminales seriales.

![Imagen de WhatsApp 2024-09-28 a las 17 40 31_eeefb47e](https://github.com/user-attachments/assets/36457c08-9276-4171-9fcc-7a99b46b49be)

![image](https://github.com/user-attachments/assets/71c7c074-240b-47c4-87bb-7af31c6739e5)

### SERVERS

En la zona de servers, encontraremos dos servers el primero, Web server que se encargara de la configuración de la pagina desde su parte visual, por esta razón solo encontraremos habilitado el servicio HTTP, con la conexiones en el puerto 80.

![image](https://github.com/user-attachments/assets/82a1abd1-1888-486c-9916-643cc9317971)

Este server tiene la dirección IP respectiva a esta zona.

![image](https://github.com/user-attachments/assets/4edc6c58-a12f-4775-bcfa-a299cdf68471)


Y el segundo, un DNS server solo se encargara de traducir la dirección IP en el dominio que buscamos, el cual según los requerimientos será las iniciales de los estudiantes que componen el grupo, en nuestro caso, jdd.net (Juan, Diego, Daniel).

![image](https://github.com/user-attachments/assets/f1dbf38e-7750-4ace-9fa5-610c8a001d10)

![image](https://github.com/user-attachments/assets/fa1e8b7a-ff8b-4163-8cb4-fd04635d9fbf)

### PRUEBA CORRECTO FUNCIONAMIENTO

Esta es nuestra topología, desde cada una de nuestros dispositivos de la RED SOHO, sin importar su VLAN tenemos acceso a la pagina web jdd.net

![image](https://github.com/user-attachments/assets/27924bbb-0141-480b-b85c-603ec9372a49)

La siguiente imagen representa la VLAN de cada dispositivo, para demostrar su correcto funcionamiento, tomare uno de cada VLAN e ingresaremos a la pagina web jdd.net

![image](https://github.com/user-attachments/assets/d2f93a63-c124-4d81-9b37-7271c20ef24e)

Desde PC1

![image](https://github.com/user-attachments/assets/df4fccc8-ad79-4450-9dc2-2a9f9d2fc729)

Desde PC2

![image](https://github.com/user-attachments/assets/2f6fe570-7ec4-4b56-a4d5-ce952a94cc67)

Desde Laptop

![image](https://github.com/user-attachments/assets/8022918d-335e-4e5b-8cf5-66bb1c662e6d)
