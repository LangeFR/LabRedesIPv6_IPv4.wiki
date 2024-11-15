# Miembros del equipo
* Juan David Cetina Gómez
* Mateo de Jesús Vanegas Correa
* Sebastián Sánchez Sandoval

# Introducción

En el contexto de la evolución tecnológica de las redes, la coexistencia de los protocolos IPv4 e IPv6 ha surgido como una necesidad fundamental para la continuidad y escalabilidad de las redes empresariales. Este laboratorio tiene como propósito principal el diseño y la implementación de una topología de red que permita la coexistencia efectiva de ambos protocolos mediante tecnologías avanzadas de migración, como Dual Stack y Tunneling. A través de este enfoque, se garantiza la compatibilidad entre dispositivos IPv4 e IPv6, lo cual es esencial para satisfacer las necesidades de comunicación y seguridad de las empresas en un entorno globalizado y altamente interconectado.

En esta práctica, se utiliza Cisco Packet Tracer para simular una red empresarial que integra múltiples segmentos LAN y enlaces WAN, configurados para soportar servicios esenciales de red y una solución de seguimiento remoto de activos. La topología incluye la configuración de VLANs y subredes que segmentan la red en función de los distintos servicios y departamentos, lo cual mejora tanto la eficiencia de la comunicación interna como la seguridad. Se establecen y configuran servicios de red fundamentales como DHCP para la asignación de direcciones IP, DNS para la resolución de nombres, y HTTP para el acceso a contenidos web, permitiendo una infraestructura de red integral y funcional.

Además, el laboratorio aborda la implementación de medidas de seguridad mediante VPN IPsec, garantizando que la transmisión de datos en la red se realice de manera segura. La configuración de VPN se ha orientado a proteger las conexiones remotas y a asegurar la privacidad de los datos, lo cual es crucial para entornos empresariales donde la confidencialidad y la integridad de la información son de alta prioridad.

La experimentación también incluye el desarrollo de aplicaciones de monitoreo remoto de activos, configuradas para comunicarse a través de sockets y facilitando el seguimiento en tiempo real de equipos críticos. Esta característica es vital en el contexto empresarial moderno, donde el control de activos es fundamental para la gestión y optimización de recursos.

Finalmente, el laboratorio culmina con una evaluación exhaustiva de los resultados obtenidos, donde se analizan las funcionalidades de la red, se identifican oportunidades de mejora y se formulan conclusiones basadas en el juicio de ingeniería. Este proceso se documenta y se presenta a través de un video explicativo, consolidando el aprendizaje y la aplicación práctica de conceptos avanzados de redes y comunicación de datos. Este informe resume el desarrollo de cada etapa del laboratorio, los desafíos encontrados, y las soluciones implementadas, proporcionando una visión integral de la arquitectura de red dual-stack en un entorno empresarial.



# Objetivos
## Objetivo General
Desarrollar una red empresarial integrada con IPv4 e IPv6 en Cisco Packet Tracer, que permita comunicación segura entre LAN y WAN, y soporte aplicaciones de seguimiento remoto de activos.

## Objetivos Específicos
1. Diseñar un esquema de direccionamiento para IPv4 e IPv6 adaptado a la topología de red empresarial.
2. Configurar servicios de red, como DHCP, DNS y HTTP, y aplicar métodos de migración como Dual Stack y Tunneling, asegurando la compatibilidad y seguridad de la red.
3. Simular y evaluar la red en Cisco Packet Tracer, implementando VPN IPsec y validando el funcionamiento de las aplicaciones de monitoreo de activos.
4. Documentar y presentar los resultados obtenidos, demostrando la funcionalidad de la red mediante un video explicativo.


# Configuracion de red


## Bogotá

### Dispositivos de Red
- **R1_BOG**: Router que conecta la red de Bogotá con otras redes a través de enlaces WAN. Soporta EIGRP y OSPFv2 para la conectividad interregional.
- **SW1_Intranet**: Switch de acceso que conecta dispositivos finales en la intranet de Bogotá y gestiona las VLANs configuradas en esta ubicación.
- **SW2_Intranet**: Segundo switch de acceso que proporciona conectividad a los PCs y dispositivos finales en la intranet de Bogotá.
- **SW3_Intranet**: Tercer switch de acceso que proporciona conectividad de manera similar al Switch 2.

### Dispositivos Finales
- **PC1, PC2, PC3, PC4**: Equipos de la VLAN "Guest" en Bogotá utilizados para tareas generales de la red interna.
- **Printer0 y Printer1**: Impresoras asignadas a la VLAN de servidores e impresoras.
- **DHCP_Server**: Servidor de DHCP configurado para asignar direcciones IP automáticamente a los dispositivos en la red.
- **Tracker App**: Aplicación de seguimiento remoto de activos en Bogotá.

---

## Madrid

### Dispositivos de Red
- **R2_ESP**: Router que conecta la red de Madrid con otras redes, incluido el enlace hacia ISP_ESP. Este dispositivo maneja rutas y conexiones de la red de Madrid.
- **Multilayer Switch0**: Switch de capa 3 que facilita la interconexión entre las VLANs de Madrid y provee rutado interno.
- **SW4_Intranet**: Switch de acceso que conecta varios dispositivos finales y mantiene la segmentación en VLANs en la intranet de Madrid.
- **SW5_Intranet**: Segundo switch de acceso para la intranet de Madrid, ampliando la conectividad para dispositivos finales.

### Dispositivos Finales
- **PC5, PC6, PC7, PC8**: Equipos de la VLAN "Guest" en Madrid, utilizados para las actividades de red en la oficina de Madrid.
- **Printer2 y Printer3**: Impresoras asignadas a la VLAN de servidores e impresoras, utilizadas en la oficina de Madrid.
- **Tracker Dashboard**: Aplicación de seguimiento de activos que permite la monitorización remota desde Madrid.

---

## DMZ

### Dispositivos de Red
- **SW_DMZ**: Switch de acceso en la zona de DMZ que conecta los servidores públicos y permite el acceso controlado a través de la red externa.

### Dispositivos Finales
- **Web_Server**: Servidor web público alojado en la DMZ para proporcionar contenido accesible desde redes externas.
- **DNS Server**: Servidor DNS configurado para resolver nombres de dominio en la red.
- **Tracker Replay**: Servidor adicional en la DMZ que apoya en las operaciones de monitorización y administración de datos de seguimiento.


# Configuracion de los Dispositivos y las Redes

## Arquitecturas y servicios 
### Configuración de VLANs

#### Bogotá
Se definieron las siguientes VLANs para la red de Bogotá:

- **VLAN 10 (Guest)**: Para los PCs 1 y 3
- **VLAN 20 (Internal)**: Para los PCs 2 y 4
- **VLAN 30 (Server)**: Para las impresoras y el servidor
- **VLAN 99 (Native)**: Para la VLAN nativa

#### Madrid
Se definieron las siguientes VLANs para la red de Madrid:

- **VLAN 40 (Guest)**: Para los PCs 5 y 8
- **VLAN 50 (Internal)**: Para los PCs 6 y 7
- **VLAN 60 (Printer)**: Para las impresoras
- **VLAN 99 (Native)**: Para la VLAN nativa





### Configuración de DHCP

#### 1. **Subinterfaces y Configuración de DHCP en el Router**
La configuración de DHCP se realizó utilizando subinterfaces en los routers, permitiendo la asignación de direcciones IPv6 dinámicas según la VLAN a la que pertenece cada dispositivo. La configuración de DHCP se dividió en dos routers principales: **R1_BOG** para la red en Bogotá y **R2_ESP** para la red en Madrid.

#### 2. **R1_BOG (Router en Bogotá)**
En **R1_BOG**, se configuraron las subinterfaces para manejar las VLANs 10, 20 y 30, asignando un pool de direcciones DHCP específico para cada una de ellas. Cada subinterfaz se configuró de la siguiente manera:

- **Subinterfaz 1.10 (VLAN 10 - Guest)**: Para dispositivos de invitado como **PC1** y **PC3**.
- **Subinterfaz 1.20 (VLAN 20 - Internal)**: Para dispositivos internos como **PC2** y **PC4**.
- **Subinterfaz 1.30 (VLAN 30 - Server)**: Para dispositivos relacionados con servidores y la impresora.

Para cada subinterfaz, se configuró un rango específico de direcciones IPv6, un **servidor DNS** y un **nombre de dominio** asociado a las VLANs.

#### 3. **R2_ESP (Router en Madrid)**
En **R2_ESP**, se configuraron subinterfaces para manejar las VLANs 40, 50 y 60, que corresponden a las siguientes VLANs de la red de Madrid:

- **Subinterfaz 0.40 (VLAN 40 - Guest)**: Para dispositivos de invitado como **PC5** y **PC8**.
- **Subinterfaz 0.50 (VLAN 50 - Internal)**: Para dispositivos internos como **PC6** y **PC7**.
- **Subinterfaz 0.60 (VLAN 60 - Printer)**: Para las impresoras.

Cada subinterfaz en **R2_ESP** también tiene configurado un pool de DHCP para asignar automáticamente direcciones IPv6 a los dispositivos conectados a esa VLAN.

#### 4. **Configuración del Pool de DHCPv6**
Para cada una de las subinterfaces, se configuraron pools de **DHCPv6** en ambos routers. Cada pool tiene la siguiente configuración:

- **Dirección de DNS**: Se configuró la dirección **2001:1200:C19::100** como servidor DNS para que los dispositivos puedan resolver nombres de dominio.
- **Prefix y Lifetime**: Para cada pool, se definió un **prefix** de 64 bits, asignando direcciones IPv6 dentro del rango adecuado para cada VLAN. Además, se especificaron los tiempos de validez y preferencia (lifetime).

#### 5. **Asignación de Direcciones IPv6 a los Dispositivos**
Una vez configurado el servidor DHCP, los dispositivos conectados a cada VLAN reciben automáticamente su dirección IPv6. Cada dispositivo obtiene su dirección dentro del rango de direcciones especificado en el **pool de DHCPv6** correspondiente, y también se asigna el servidor DNS configurado.


### DNS

### Resumen de la Configuración del Servidor DNS

La configuración del servidor DNS en la red se realizó para permitir la resolución de nombres de dominio, específicamente para el acceso a los servidores web a través de un nombre de dominio personalizado. El servidor DNS gestiona las consultas de nombres de dominio de los dispositivos en ambas intranets de Bogotá y España, resolviendo los nombres de dominio a las direcciones IP correspondientes de los servidores web.

En el servidor DNS, se configuró el dominio con el nombre `jms.net`, asegurando que tanto los usuarios de Bogotá como de España pudieran acceder al servidor web utilizando este nombre de dominio. El servidor DNS fue configurado para responder las consultas de nombres de dominio realizadas por los dispositivos dentro de la red interna, proporcionando la dirección IP correcta del servidor web.

Sin embargo, el servidor DHCP no logró comunicar correctamente los dispositivos con el servidor DNS, ya que, a pesar de que el servidor DHCP brinda las direcciones IP a los dispositivos, no estaba brindándoles la dirección del DNS, por lo que los dispositivos de ambas intranets no podían acceder a la página 'jms.nwt' por ninguno de los puertos especificados en las ACLs. El servidor DNS también fue configurado para garantizar que las solicitudes de resolución de nombres se dirigieran a los servidores correspondientes, lo que facilita la comunicación entre los usuarios y los servidores web de cada intranet. La configuración completa de este servicio se puede verificar en los archivos `.txt` de configuración de los routers y servidores.

### EIGRP


### Configuración de Dual Stack

En la configuración de la red, se habilitó **dual stack**, permitiendo la coexistencia de **IPv4** e **IPv6** en los dispositivos y routers de la red. La configuración de **dual stack** asegura que tanto los dispositivos con direcciones **IPv4** como los que usan **IPv6** puedan comunicarse sin problemas dentro de la misma red. 

#### Implementación en la Red

- **R1_BOG** y **R2_ESP** configuraron subinterfaces para cada VLAN, asignando direcciones **IPv6** y permitiendo la conectividad tanto en **IPv4** como en **IPv6**.
- En los dispositivos, se asignaron direcciones **IPv6** a través de **DHCPv6**, pero sin interferir con la configuración de **IPv4**.
  
#### Configuración en el Switch

En el **multilayer switch** de Madrid y en el **switch DMZ**, se ejecutó el siguiente comando para garantizar que el switch pueda manejar **IPv4** e **IPv6** simultáneamente:
`sdm prefer dual-ipv4-and-ipv6 default`

Este comando habilita el soporte de ambas pilas de direcciones, **IPv4** e **IPv6**, asegurando que el tráfico de ambos protocolos pueda fluir sin problemas a través de la red, manteniendo una configuración eficiente para la transición entre ambos.



### [Tunneling](https://github.com/LangeFR/LabRedesIPv6_IPv4/wiki/Procedimiento#6-tunneling-vpn-e-ipsec)

#### Tunneling con RIP:

El tunneling es una técnica que permite que los paquetes de un protocolo, como IPv6, viajen a través de una red que solo soporta otro protocolo, como IPv4. En este laboratorio, se intentó utilizar RIPng (Routing Information Protocol para IPv6) sobre un túnel IPv6 sobre IPv4. El propósito era permitir que los paquetes IPv6 fueran encapsulados dentro de paquetes IPv4 para ser transmitidos a través de redes que no soportan IPv6 nativamente.

El proceso de tunneling funciona creando una "túnel lógico" entre dos routers, a través del cual los paquetes IPv6 viajan encapsulados en paquetes IPv4. Esto es útil cuando se está en transición de IPv4 a IPv6 o cuando algunas partes de la red aún no soportan IPv6 de forma nativa.

#### Protocólos de Enrutamiento: EIGRP y OSPFv2

##### EIGRP (Enhanced Interior Gateway Routing Protocol):
EIGRP es un protocolo de enrutamiento avanzado que permite a los routers intercambiar información de enrutamiento dentro de una red. En este laboratorio, se configuró EIGRP para IPv6 en los routers de Bogotá y Madrid, permitiendo que las rutas IPv6 se compartieran de manera eficiente entre los dispositivos de ambas ciudades.
OSPFv2 (Open Shortest Path First):
OSPFv2 es un protocolo de enrutamiento utilizado para IPv4. Se utilizó en el laboratorio para la comunicación entre las redes de Bogotá y Madrid a través de los enlaces WAN. OSPFv2 permite que los routers mantengan tablas de enrutamiento actualizadas y encuentren la ruta más eficiente para enviar los paquetes.
Problema con el Tunneling

Aunque se intentó implementar el tunneling con RIPng para permitir la comunicación de IPv6 a través de una red IPv4, no funcionó correctamente. El motivo principal fue una configuración incorrecta de las interfaces IPv6 en los routers, lo que impidió que los paquetes IPv6 pudieran ser correctamente encapsulados dentro de los paquetes IPv4.

Debido a que las interfaces IPv6 no estaban configuradas adecuadamente en algunos routers, las rutas IPv6 no pudieron propagarse correctamente, lo que afectó la capacidad del túnel para transmitir información entre las dos redes. Este problema dejó sin efecto el intento de utilizar el tunneling como método de comunicación entre las redes de Bogotá y Madrid.

### Conclusiones
#### Coexistencia de IPv4 e IPv6
La implementación de una red dual stack, que permite la coexistencia de IPv4 e IPv6, es fundamental para la transición gradual entre ambos protocolos, especialmente en entornos empresariales donde no todos los dispositivos y aplicaciones están preparados para trabajar exclusivamente con IPv6. La configuración exitosa de IPv4 e IPv6 en paralelo garantiza la comunicación entre dispositivos de ambas generaciones y facilita la adaptación a la evolución de las redes.

#### Desafíos de la Migración a IPv6
Si bien la coexistencia de IPv4 e IPv6 es posible y funcional, la migración completa a IPv6 sigue siendo un desafío técnico, especialmente al integrar tecnologías de enrutamiento como RIPng, EIGRP y OSPFv2. La configuración incorrecta de las interfaces y la falta de compatibilidad total entre dispositivos y protocolos pueden dificultar la implementación efectiva de IPv6, lo que resalta la necesidad de pruebas exhaustivas y una planificación detallada.

#### Importancia del Enrutamiento y la Configuración Correcta
Los protocolos de enrutamiento como EIGRP y OSPFv2 desempeñan un papel clave en la gestión de las rutas dentro de las redes y entre diferentes regiones. La correcta configuración de estos protocolos garantiza una comunicación eficiente y sin interrupciones dentro de las redes internas y entre sitios remotos, como es el caso de las conexiones entre Bogotá y Madrid. Estos protocolos deben ser adaptados tanto para IPv4 como para IPv6 para asegurar que ambas pilas de direcciones trabajen de manera fluida.

##### Retos del Tunneling
El uso de tunneling para permitir la comunicación de IPv6 sobre IPv4 es una solución útil en escenarios donde no todos los segmentos de la red soportan IPv6. Sin embargo, el proceso de configuración de túneles puede ser complejo y propenso a errores, como se evidenció en este laboratorio. La implementación de RIPng para el enrutamiento a través de túneles IPv6 sobre IPv4 no funcionó como se esperaba debido a errores en la configuración de las interfaces IPv6. Este fallo destaca la importancia de validar cada paso de la configuración para evitar problemas en la conectividad y la comunicación.

#### Seguridad en Redes Empresariales
La implementación de medidas de seguridad, como VPN IPsec, es crucial en redes empresariales, especialmente en entornos interconectados globalmente. El uso de VPNs garantiza que la transmisión de datos a través de redes públicas o no confiables sea segura, protegiendo la confidencialidad e integridad de la información. En este laboratorio, se destacó la importancia de integrar servicios de seguridad desde el diseño de la red, con especial atención a las configuraciones de acceso y las ACLs (listas de control de acceso) para gestionar el tráfico.

#### Administración y Monitoreo de Activos
La monitoreo remoto de activos se ha convertido en una herramienta esencial en la gestión empresarial moderna. El uso de aplicaciones de seguimiento de activos, como la configurada en este laboratorio, permite a las empresas optimizar sus recursos, mejorar la gestión de inventarios y asegurar que los equipos críticos estén siempre bajo vigilancia. La correcta integración de estas aplicaciones con la red garantiza una comunicación eficiente y en tiempo real para la administración remota.

#### Importancia de la Documentación y Validación
La documentación detallada y la validación de configuraciones son fundamentales para garantizar que las redes funcionen correctamente. A pesar de los desafíos encontrados en el laboratorio, la documentación del proceso de configuración y los resultados obtenidos proporcionan una base sólida para futuras mejoras y ajustes en la infraestructura de red.