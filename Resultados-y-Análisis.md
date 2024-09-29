Puntos solicitados en la sección de Resultados y Análisis

La IP de la RED SOHO esta dada a partir de la imagen dada mas X en el segundo octeto, y X en nuestro caso es 4

![image](https://github.com/user-attachments/assets/fa7464c3-85e3-469a-8f95-fb5b95e97608)

Es decir que nuestra IP para la RED SOHO seria 172.20.0.0/16 con una mascara de red 255.255.0.0 siendo una IPv4 clase B privada, pero esto no es suficiente, puesto que debemos generar 4 redes VLAN, la red VLAN 20 Guest, la red VLAN 40 Internal, la red VLAN 55 y la red VLAN 99 nativa, las dos primeras requieren 1022 clientes y las dos ultimas de 254 clientes. 
Por lo tanto Aplicando nuestros conocimientos de redes,  esta mascara de red no esta indicando que los primeros 16 bits, o los 2 primeros octetos, son unos, esta parte es inmovible, es la dirección de red, para lograr hacer un Subneteo debemos cambiar la proporción del host, en este caso buscando una red VLAN que contenga 1022 o 254 clientes. Teniendo en cuenta lo anterior, solo modificaremos la proporción de host, para esto necesitamos elevar 2 a la n, dos debido a que estamos trabajando en bits (1 o 0), y buscaremos n esperando que el resultado abarque la redes necesarias, este n será el numero de 0, es decir la parte del host que necesitaremos, el resto lo completaremos con unos.

![image](https://github.com/user-attachments/assets/3e5e1120-1ca9-475d-8130-4a656b01de77)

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