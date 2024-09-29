Puntos solicitados en la sección de Resultados y Análisis

# Diseño estructurado

**- Cuantas subredes necesitamos?**

-Necesitamos 4 subredes, VLAN ID 20 - Guest, VLAN ID 40 - Internal, VLAN ID 55, VLAN ID 99-Native

**- Cuantas dispositivos/hosts necesita cada subred?**

-VLAN ID 20 - Guest = 1022
-VLAN ID 40 - Guest = 1022
-VLAN ID 55 - Guest = 254
-VLAN ID 99 - Guest = 254

**- Que dispositivos/interfaces hacen parte de la subred?**

-VLAN ID 20 - Guest = PC1, PC3, Smartphone
-VLAN ID 40 - Guest = PC2, PC4, Tablet
-VLAN ID 55 - Guest = Server, Printer, Laptop
-VLAN ID 99 - Guest = Switch y Routers

**- Cuales partes de la mi red usan dirección privada y cuales dirección publica?**

DIRECCIONES PRIVADAS: La RED SOHO con sus distintas VLANS utiliza direcciones privadas internas en el rango 172.20.0.0/16.
DIRECCIONES PUBLICAS: En los Routers R_SOHO y los ISP, como ISP_BOG, ISP_TX, ISP_NET, se utiliza direcciones publicas para el enrutamiento entre los Routers que conectan la RED SOHO con el internet y luego con el Server que van en el rango 11.31.9.0/24. Por otro lado, los Servers también usan una subred publica que va en el rango 161.130.5.0/24

**- Donde debería conservarse la dirección?**

En dispositivos Routers o Switches, y servidores los cuales nunca deberían cambiar su dirección, esto porque son dispositivos privilegiados dentro de la red, o son necesarios para la configuración y conectividad.

**- Como la dirección de dispositivos debería ser asignada?**

En aquellos dispositivos donde su IP ser única, esta debería ser agregada de manera estática, o si es en DCHP reservando una IP para ellos, y para todos los demás dispositivos se debe asignar por DCHP, debido a que la red puede crecer cada día o cambiar sus dispositivos, además de que son redes muy grandes, no es viable asignar una por una hasta completar los 1022 o 254 hosts.

# Desarrollo del esquema de direccionamiento IPv4

La IP de la RED SOHO esta dada a partir de la imagen dada mas X en el segundo octeto, y X en nuestro caso es 4

![image](https://github.com/user-attachments/assets/fa7464c3-85e3-469a-8f95-fb5b95e97608)

Es decir que nuestra IP para la RED SOHO seria 172.20.0.0/16 con una mascara de red 255.255.0.0 siendo una IPv4 clase B privada, pero esto no es suficiente, puesto que debemos generar 4 redes VLAN, la red VLAN 20 Guest, la red VLAN 40 Internal, la red VLAN 55 y la red VLAN 99 nativa, las dos primeras requieren 1022 clientes y las dos ultimas de 254 clientes. 
Por lo tanto Aplicando nuestros conocimientos de redes,  esta mascara de red no esta indicando que los primeros 16 bits, o los 2 primeros octetos, son unos, esta parte es inmovible, es la dirección de red, para lograr hacer un Subneteo debemos cambiar la proporción del host, en este caso buscando una red VLAN que contenga 1022 o 254 clientes. Teniendo en cuenta lo anterior, solo modificaremos la proporción de host, para esto necesitamos elevar 2 a la n, dos debido a que estamos trabajando en bits (1 o 0), y buscaremos n esperando que el resultado abarque la redes necesarias, este n será el numero de 0, es decir la parte del host que necesitaremos, el resto lo completaremos con unos.

![image](https://github.com/user-attachments/assets/3e5e1120-1ca9-475d-8130-4a656b01de77) [1]

## VLAN 20
n=10 | 2^n = 1024 | 1024-2 = 1022

Así cumplimos con los clientes o host. Entonces continuaremos modificando nuestra mascara de red, antes la mascara de red era 255.255.0.0, con 16 unos, esta parte es inmóvil, esta es la proporción de dirección de red, con el n que hallamos, modificaremos la proporción de host, n significaran el numero de 0 y lo demás serán unos, contando de derecha a izquierda, por lo tanto nuestra mascara de red quedaría 255.255.252.0 con un incremente de 4 por lo que el rango varia entre 172.20.0.0 (Net Id) hasta 172.20.3.255 (Broadcast). Para hallar Net ID debemos realizar una operación and con la mascara y la IP, y para broadcast debemos hacer también una operación and hasta el ultimo 1 de la mascara de red, el resto se completa con unos.


## VLAN 40
n=10 | 2^n = 1024 | 1024-2 = 1022

Así cumplimos con los clientes o host. Entonces continuaremos modificando nuestra mascara de red, antes la mascara de red era 255.255.0.0, con 16 unos, esta parte es inmóvil, esta es la proporción de dirección de red, con el n que hallamos, modificaremos la proporción de host, n significaran el numero de 0 y lo demás serán unos, contando de derecha a izquierda, por lo tanto nuestra mascara de red quedaría 255.255.252.0 con un incremente de 4 por lo que el rango varia entre 172.20.4.0 (Net Id) hasta 172.20.7.255 (Broadcast). Para hallar Net ID debemos realizar una operación and con la mascara y la IP, y para broadcast debemos hacer también una operación and hasta el ultimo 1 de la mascara de red, el resto se completa con unos.

## VLAN 55
n=8 | 2^n = 256 | 1024-2 = 254

Así cumplimos con los clientes o host. Entonces continuaremos modificando nuestra mascara de red, antes la mascara de red era 255.255.0.0, con 16 unos, esta parte es inmóvil, esta es la proporción de dirección de red, con el n que hallamos, modificaremos la proporción de host, n significaran el numero de 0 y lo demás serán unos, contando de derecha a izquierda, por lo tanto nuestra mascara de red quedaría 255.255.255.0 con un incremente de 1 por lo que el rango varia entre 172.20.8.0 (Net Id) hasta 172.20.8.255 (Broadcast). Para hallar Net ID debemos realizar una operación and con la mascara y la IP, y para broadcast debemos hacer también una operación and hasta el ultimo 1 de la mascara de red, el resto se completa con unos.

## VLAN 99
n=8 | 2^n = 256 | 1024-2 = 254

Así cumplimos con los clientes o host. Entonces continuaremos modificando nuestra mascara de red, antes la mascara de red era 255.255.0.0, con 16 unos, esta parte es inmóvil, esta es la proporción de dirección de red, con el n que hallamos, modificaremos la proporción de host, n significaran el numero de 0 y lo demás serán unos, contando de derecha a izquierda, por lo tanto nuestra mascara de red quedaría 255.255.255.0 con un incremente de 1 por lo que el rango varia entre 172.20.9.0 (Net Id) hasta 172.20.9.255 (Broadcast). Para hallar Net ID debemos realizar una operación and con la mascara y la IP, y para broadcast debemos hacer también una operación and hasta el ultimo 1 de la mascara de red, el resto se completa con unos.

# Tabla de Subneteo

![image](https://github.com/user-attachments/assets/e820da47-d271-41c0-b01b-3cadbac6a5b0)

# SERVICIOS Y PROTOCOLOS DE RED REQUERIDOS

## DHCP

Dentro de nuestra RED SOHO tenemos un server DCHP el cual tiene configurado cada una de las VLANS, con su respetivo Gateway, DNS server, Start IP address, Subnet Mask y Max User.

![image](https://github.com/user-attachments/assets/6188729b-690b-4e1e-9560-48dd70cdcbc9)

Cada dispositivo que quiera hacer parte de la RED SOHO lo hará de forma Dinámica, y aquí entra en juego nuestro server DCHP, cada vez que un dispositivo independientemente de la VLAN a la q se conecte, desee una dirección IP, hará una petición al Router el cual lo dirigirá al server DCHP, por esto el server DCHP tiene cada una de las VLANS registradas, además es importante aclarar que también tiene configurado el DNS server, para así conocer la IP del Dominio cuando se desee entrar a la pagina web, en este DCHP server las direcciones que se otorgaran comenzaran desde 10 IP después a la inicial, lo cual se decidió para que estas IP puedan ser usadas para dispositivos de configuración, como access point, pensando en el crecimiento o futuros cambios en la red. Las IP iniciaran desde 172.20.0.10 , 172.20.4.10, 172.20.8.10 y 172.20.9.10 cada una correspondiente a las VLAN 20, 40, 55 y 99 respectivamente. [3]

![image](https://github.com/user-attachments/assets/02da3e2f-10f3-4f57-b883-235d888213a1)

Y por esta misma razón el máximo de usuarios no será el requerido, 1022 o 254, si no que bajara en 8, ya que al hacer el Subneteo ya le habíamos restado dos IP para dispositivos como el Router.

![image](https://github.com/user-attachments/assets/83e0c7d5-ee69-46c0-a90f-d520e02254e9)

El PC1 como muchos otros dispositivos de la RED SOHO, obtienen su dirección IP de esta manera, el esta conectado en la VLAN 20, por lo tanto el servidor DCHP le proporcionara una IP dentro del rango anteriormente configurado en el, al igual que le otorgara el DNS server y el Default Gateway. 

![image](https://github.com/user-attachments/assets/4f0f41ad-7660-49f4-89f9-f00997fac890)

## NAT

NAT es la traducción de direcciones de la red, permite que múltiples dispositivos dentro de una red local, que usan direcciones IP privadas, puedan acceder a recursos externos en internet utilizando una dirección IP publica, y como anterior mente lo mencionamos, en este laboratorio encontramos ambos tipos de direciones, tanto publicas como privadas, pero solo encontraremos IP privadas dentro de la RED SOHO, por lo tanto en el Router R_SOHO podremos evidenciar esta configuración:

![image](https://github.com/user-attachments/assets/23f91a35-f898-4fbf-949a-5d8eac442176)

Si no fijamos, en este caso desde 3 dispositivos en la RED SOHO se hicieron peticiones al servidor, o se enviaron paquetes fuera de la RED SOHO, pero nos enfocaremos en el primero. Inside hace referencia al lugar de salida de paquetes, y Outside al lugar de llegada, Global hacer referencia a la IP publica, y Inside a la IP privada, al revisar la columna Inside local encontremos la IP privada del dispositivo, el cual pertenece a la VLAN 40, esto lo sabemos por su rango de IP ya que la VLAN 40 de 172.20.4.0 hasta 172.20.7.255. Pero tenemos además 3 columnas adicionales, la primera, Inside Global hace referencia a la IP publica que se le esta dando a ese paquete que sale de la RED SOHO, es el trabajo de NAT traduciendo de IP privada a publica y como habíamos visto, nuestras IP publica estaría en el rango de 200.190.4.0, lo cual coincide perfectamente. Si nos fijamos en la dos ultimas columnas de la imagen anterior podemos evidenciar que tiene la misma dirección IP, y esto es por que estas IP son del servidor, y el cual maneja IP Publicas por lo que NAT no tiene q traducir, tanto Outside Local como Outside Global son iguales.

Además con NAT podemos tener un nivel o capa de seguridad utilizando access list, que le permitirá solo ciertas IP [2]

## DNS

El servidor DNS se encarga de traducir una dirección IP a un dominio, en nuestro caso "jdd.net", la dirección que le asignamos a este dominio es la misma que se ve reflejada en la configuración del servidor DCHP en la RED SOHO, permitiendo así la conexión con la pagina web.

![image](https://github.com/user-attachments/assets/b8a62719-4dd0-4712-a35e-0ba01717ffc4)

## OSPF ENRUTAMIENTO

Este protocolo de enrutamiento es usado para determinar la mejor Ruta para enviar paquetes de datos, esta basado en el algoritmo de Dijkstra, OSPF a diferencia de RIP utiliza una base de datos de estado de enlace que le permite tener una vista completa de la red para calcular la ruta de mas eficiente.

Por ejemplo tomaremos ISP_NET, el cual esta conectado de manera serial directamente con ISP_BOG e ISP_TX, pero no conoce de la existencia de R_SOHO o a R_Server.

![image](https://github.com/user-attachments/assets/ae03dd02-6074-4287-9c53-1ce72b9b8b70)

Pero con OSPF es distinto, gracias a este protocolo ISP_NET aunque no esta directamente conectado a R_SOHO, conoce sobre el, sobre su conexion serial con ISP_BOG, gracias a la  base de datos de estado de enlace del protocolo OSPF lo cual permite tener una vista completa para tomar el mejor camino, en la siguiente imagen podemos evidenciar desde el Neighbor ID como ISP_NET conoce a R_SOHO y a R_Server ya que estas IP son sus IP publica. [4]

![image](https://github.com/user-attachments/assets/8d08d27c-a543-4e59-99f5-4517c9a45707)

## STP

STP es un protocolo de red utilizado para evitar bucles en redes que contienen varios switches conectados entre si, donde pueden haber caminos redundantes con problemas de bucles de broadcast.

![image](https://github.com/user-attachments/assets/d17cfc96-fec7-4f05-b260-c27f7bfa9afb)

En este switch, para la VLAN 20, esta configurado de tal forma que la salida Fa 0/4 es un puerto designado, la salida Fa 0/3 es un puerto Root, la salida Fa 0/1 es un puerto Alternativo, y la salida Fa 0/2 es un puerto Designado. Evitando así bucles broadcast entre los switch.

# Flujo de bidireccionalidad

- VLAN 20

PC1 TO WEB SERVER

![image](https://github.com/user-attachments/assets/37fa5903-0240-4a73-ae49-841ac7de1767)

![image](https://github.com/user-attachments/assets/1ff6c3b2-7d0f-4158-8276-fa13cefdc95c)

PC1 TO GATE WAY

![image](https://github.com/user-attachments/assets/68da6806-2006-4bf1-b963-a876da2a2782)

- VLAN 40

PC2 TO WEB SERVER

![image](https://github.com/user-attachments/assets/73b36d92-2e8c-434a-b530-ef869d06b343)

![image](https://github.com/user-attachments/assets/316bbc28-7558-4c49-9fb3-afdae57a2021)

PC2 TO GATE WAY

![image](https://github.com/user-attachments/assets/4daec90c-00d5-473f-8e11-8ccc373e26a6)

- VLAN 55

LAPTOP TO WEB SERVER

![image](https://github.com/user-attachments/assets/e1c7896e-098a-46e7-9d77-b6ba0bd98683)

![image](https://github.com/user-attachments/assets/24f2924f-bff1-48d8-b5c7-affc704773ea)

LAPTOP TO GATE WAY

![image](https://github.com/user-attachments/assets/4c1014fb-0085-4494-a940-83a486eb5483)


## Referencias

[1] “Redes Informáticas EESTNº 2 Berisso”. Accedido el 7 de septiembre de 2024. [En línea]. Disponible: https://redesxdc.blogspot.com/p/mascaras-de-red-cuando-dos-o-mas-redes.html

[2] Joshelu. “NAT (Network Address Translation): Qué es y cómo funciona”. xatakamovil. Accedido el 27 de septiembre de 2024. [En línea]. Disponible: https://www.xatakamovil.com/conectividad/nat-network-address-translation-que-es-y-como-funciona

[3] Equipo editorial de IONOS. “El DHCP y la configuración de redes”. IONOS Digital Guide. Accedido el 29 de septiembre de 2024. [En línea]. Disponible: https://www.ionos.com/es-us/digitalguide/servidores/configuracion/que-es-el-dhcp-y-como-funciona/

[4] O. Polanco Sarmiento, “PROTOCOLO DE ENRUTAMIENTO IP: ABRIR PRIMERO LA RUTA MÁS CORTA (OPEN SHOREST PATH FIRST - OSPF)”, en Laboratorio de Redes y Comunicaciones. Univ. Del Val., 2012, pp. 171–184.
