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

### Dispositivos Finales
- **PC1, PC2, PC3, PC4**: Estaciones de trabajo conectadas a la red Intranet de Bogotá, cada una en una VLAN específica para segmentación de tráfico.
- **Printer0, Printer1**: Impresoras de red accesibles para los usuarios en la Intranet de Bogotá.
- **Tracker App**: Aplicación para la gestión y monitoreo de activos dentro de la red de Bogotá.

### Dispositivos de Red
- **Router R1_BOG**: Router principal que conecta la Intranet de Bogotá con el resto de la red y con la DMZ.
- **SW1_Intranet, SW2_Intranet**: Switches de acceso para la distribución de conexión a los dispositivos finales en la Intranet de Bogotá.
- **Multilayer Switch**: Switch de capa 3 utilizado para el enrutamiento interno entre VLANs en la Intranet de Bogotá.

---

## Madrid

### Dispositivos Finales
- **PC5, PC6, PC7, PC8**: Estaciones de trabajo conectadas a la Intranet de Madrid, cada una asignada a una VLAN específica para segmentación de tráfico.
- **Printer2, Printer3**: Impresoras de red accesibles para los usuarios en la Intranet de Madrid.
- **Tracker Dashboard**: Aplicación de monitoreo en tiempo real para el seguimiento de activos en la red de Madrid.

### Dispositivos de Red
- **Router R2_ESP**: Router principal que conecta la Intranet de Madrid con el resto de la red a través del ISP.
- **Multilayer Switch**: Switch de capa 3 en la Intranet de Madrid que gestiona el enrutamiento interno entre VLANs y la conexión con el router R2_ESP.
- **SW4_Intranet, SW5_Intranet**: Switches de acceso que conectan los dispositivos finales en la red de Madrid.

---

## ISP / Internet

### Dispositivos de Red
- **ISP_BOG, ISP_ESP, ISP_NET, ISP_FL**: Routers intermedios que facilitan la interconexión WAN entre las diferentes ubicaciones de la red. Utilizan protocolos de enrutamiento como EIGRP y OSPF para la gestión eficiente del tráfico.

---

## DMZ

### Dispositivos de Red
- **SW_DMZ**: Switch que conecta los servidores públicos de la DMZ con el router R1_BOG.

### Servidores
- **DNS Server**: Facilita la resolución de nombres para los dispositivos en la DMZ y la red pública.
- **Web Server**: Servidor web accesible para usuarios externos.
- **Tracker Server**: Servidor en la DMZ especializado en la gestión de activos para visibilidad pública.


