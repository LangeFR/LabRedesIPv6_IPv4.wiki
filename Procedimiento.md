## 1. Esquema de direccionamiento IPv6 e IPv4
![image](https://github.com/user-attachments/assets/4c9c543f-6f53-43e0-aa15-95479b4b572e)

## 2. Topología de red
![image](https://github.com/user-attachments/assets/4b8b27af-0fb1-4cc3-a573-746f6168bddc)

## [3. Servicios de red requeridos](https://github.com/LangeFR/LabRedesIPv6_IPv4/wiki#configuracion-de-los-dispositivos-y-las-redes)


## 4. Configuracion ACL

La configuración de las listas de control de acceso (ACLs) en los routers de Bogotá y España se realiza para controlar el acceso a la página web alojada en el servidor web (jms.net). En el Router de Bogotá, se configuran dos ACLs: una para bloquear el acceso al puerto 80 (HTTP) para los usuarios trabajadores, permitiendo solo HTTPS (puerto 443), y otra para permitir solo HTTP (puerto 80) para los usuarios invitados. Las ACLs se aplican a las interfaces de salida hacia el servidor web para garantizar que solo los usuarios autorizados accedan según los puertos especificados.

En el Router de España, se configuran otras dos ACLs de manera bastante similar a las de Bogotá: una para permitir que los usuarios trabajadores solo accedan al servidor web mediante HTTPS (puerto 443), y otra para restringir a los usuarios invitados a acceder solo por HTTP (puerto 80). Estas ACLs se aplican a las interfaces correspondientes para controlar el flujo de tráfico y garantizar que los usuarios solo puedan acceder a la página web a través de los puertos permitidos.

Toda la configuración de las ACLs, incluida la creación y aplicación de las mismas en las interfaces correspondientes, está reflejada en el archivo `.txt` de la configuración de los routers. Además, se configura un servidor DNS para con el dominio 'jms.net', al cual los usuarios mencionados anteriormente podrán acceder mediante su respectivo puerto según las ACLs.

## 5. Protocolos Comunicación Intra e Inter VLANs

Se configuraron **trunks IEEE 802.1Q** para permitir la comunicación entre diferentes VLANs. Los puertos entre switches y entre el router y los switches fueron configurados como **trunk** para transportar múltiples VLANs.

- **Enlaces trunk en los switches**:  
  Configuración de puertos como **trunk** y asignación de VLANs permitidas:

`Switch(config)#interface Fa0/1`

`Switch(config-if)#switchport mode trunk`

`Switch(config-if)#switchport trunk encapsulation dot1q`

`Switch(config-if)#switchport trunk allowed vlan 10,20,30,99`


- **Enrutamiento Inter-VLAN**:  
Se utilizó **Router-on-a-Stick** con subinterfaces configuradas en el router para cada VLAN:


`Router(config)#interface FastEthernet0/1.10`

`Router(config-subif)#encapsulation dot1Q 10`

`Router(config-subif)#ipv6 address 2001:1200:A19:10::1/64`


- **Protocolo de Enrutamiento**:  
Se configuró **OSPFv3** para la propagación de rutas IPv6 entre VLANs.

Esto permitió la comunicación **intra-VLAN** e **inter-VLAN** .


**--------------------------------------------------------------------EIGRP----------------------------------------------------------------**

## 6. Tunneling VPN e IPsec

En la configuración del tunneling entre los routers de Bogotá y España, se intentó establecer un túnel GRE (Generic Routing Encapsulation) utilizando las direcciones IP de los interfaces seriales conectados a los ISPs correspondientes. En el Router de Bogotá, se configuró el túnel con la dirección IP de su interfaz serial 0/3/0 como la source y la dirección IP del Router de España como la destination. Lo mismo se hizo en el Router de España, configurando su interfaz serial 0/3/0 como source y la dirección IP del Router de Bogotá como destination.

Sin embargo, a pesar de realizar las configuraciones de túneles en ambos routers, no se logró establecer la conexión entre el Router de Bogotá y el Router de España. La configuración de los túneles no permitió que los routers pudieran comunicarse directamente a través del túnel GRE, a pesar de que ambos routers sí pudieron comunicarse con su respectivo ISP, lo que indica que las configuraciones en los routers y sus ISPs son correctas y funcionales.

De igual manera, la configuración realizada puede ser visualizada en el archivo '.txt' de la configuración de los routers, donde se evidencia que el tunneling se realizó de manera adecuada, teniendo en cuenta las direcciones IP de los routers y las conexiones seriales que existen entre ellos.

## 7. SNMP

### Resumen de la Configuración de SNMP

La configuración del SNMP en los routers de Bogotá y España se realizó para permitir la gestión de dispositivos de red a través de SNMP, utilizando las comunidades `public` (lectura) y `private` (lectura-escritura). El SNMP se configuró de manera que se restringiera el acceso a través de Access Control Lists (ACLs) para asegurar que solo las redes específicas puedan acceder al servicio SNMP.

En el router de Bogotá, se configuraron dos comunidades SNMP: una de solo lectura (`public`) y otra de lectura-escritura (`private`). Luego, se crearon las ACLs en IPv6, mencionadas en el apartado de ACLs para permitir que el tráfico SNMP solo proviniera de la red `2001:1200:B29::/64` y bloquear el tráfico SNMP desde otras fuentes. Estas ACLs se aplicaron en la interfaz correspondiente para permitir el acceso desde redes específicas y bloquear el acceso no autorizado.

De manera similar, en el router de España, se configuraron las comunidades SNMP y se crearon ACLs específicas para permitir el acceso solo a las redes de confianza, además de bloquear el tráfico no deseado en las interfaces adecuadas. Esta configuración asegura que el tráfico SNMP se filtre correctamente y que los routers solo sean gestionados a través de las redes autorizadas. Aunque los pasos para configurar SNMP fueron los mismos en ambos routers, se usaron diferentes direcciones IP y subinterfaces para cada red.

La configuración completa de SNMP y ACLs se puede visualizar en los archivos `.txt` de las configuraciones de ambos routers, donde se especifican las ACLs aplicadas en cada interfaz y las comunidades configuradas para la gestión SNMP.

## 8. Servicios Adicionales

Durante el desarrollo del laboratorio, no fue necesario configurar o utilizar servicios adicionales más allá de los requeridos inicialmente. Todos los objetivos fueron alcanzados utilizando únicamente las funcionalidades especificadas en el diseño, como VLANs, DHCP, DNS y los protocolos de enrutamiento.


## 9. App
