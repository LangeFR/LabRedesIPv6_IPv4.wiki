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





### DHCP
La configuración de DHCP se realizó de acuerdo a las VLANs definidas en la red. Se utilizaron subinterfaces en los routers para asignar direcciones IPv6 a los dispositivos en función de su VLAN.

#### R1_BOG (Router en Bogotá)
Se configuraron las siguientes subinterfaces para cada VLAN:

- **VLAN 10 (Guest)**: Subinterfaz 1.10
- **VLAN 20 (Internal)**: Subinterfaz 1.20
- **VLAN 30 (Server)**: Subinterfaz 1.30

#### R2_ESP (Router en Madrid)
Se configuraron las siguientes subinterfaces para cada VLAN:

- **VLAN 40 (Guest)**: Subinterfaz 0.40
- **VLAN 50 (Internal)**: Subinterfaz 0.50
- **VLAN 60 (Printer)**: Subinterfaz 0.60

Cada dispositivo conectado a la respectiva VLAN recibe su dirección IPv6 automáticamente a través de DHCP, asignando las direcciones según el rango configurado para cada VLAN.

- DNS
- EIGRP
- Dual stack
- Tunneling 