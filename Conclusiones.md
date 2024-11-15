# Desafíos

Durante la configuración de la red y la implementación de los servicios, surgieron diversos desafíos que requirieron ajustes específicos en los dispositivos. A continuación, se detallan los principales problemas encontrados y cómo se abordaron:

1. **Habilitar IPv6**  
   A diferencia de los switches estándar, el multilayer switch presentó limitaciones para manejar IPv6 inicialmente. Aunque el comando `ipv6 unicast-routing` es común para habilitar el enrutamiento IPv6, este dispositivo no lo aceptó hasta que se configuró el siguiente comando:  

`sdm prefer dual-ipv4-and-ipv6 default`

Este ajuste fue necesario para que el switch pudiese gestionar tanto IPv4 como IPv6 de manera simultánea, habilitando el modo dual stack. Este comportamiento resaltó la importancia de comprender las diferencias en los perfiles de hardware entre los switches y los multilayer switches.

2. **Servicio DNS**  
A pesar de haber configurado correctamente los pools DHCPv6 con la opción del servidor DNS (`dns-server`) y establecer los saltos correctos para las subinterfaces, el campo de DNS no se reflejó en los clientes.  
- Los dispositivos sí recibieron direcciones IPv6 válidas asignadas por **DHCPv6** según sus respectivas VLANs. Sin embargo, el campo correspondiente a **DNS** permaneció vacío en los clientes, lo que impidió realizar resoluciones de nombres.  
- Este problema persistió incluso después de verificar el estado del servidor DNS y de que los pings numéricos al servidor fueran exitosos.  
- La solución aún no está clara, pero podría estar relacionada con configuraciones específicas de los switches o con limitaciones en los clientes.



# Conclusiones

## Coexistencia de IPv4 e IPv6
La implementación de una red dual stack, que permite la coexistencia de IPv4 e IPv6, es fundamental para la transición gradual entre ambos protocolos, especialmente en entornos empresariales donde no todos los dispositivos y aplicaciones están preparados para trabajar exclusivamente con IPv6. La configuración exitosa de IPv4 e IPv6 en paralelo garantiza la comunicación entre dispositivos de ambas generaciones y facilita la adaptación a la evolución de las redes.

## Desafíos de la Migración a IPv6
Si bien la coexistencia de IPv4 e IPv6 es posible y funcional, la migración completa a IPv6 sigue siendo un desafío técnico, especialmente al integrar tecnologías de enrutamiento como RIPng, EIGRP y OSPFv2. La configuración incorrecta de las interfaces y la falta de compatibilidad total entre dispositivos y protocolos pueden dificultar la implementación efectiva de IPv6, lo que resalta la necesidad de pruebas exhaustivas y una planificación detallada.

## Importancia del Enrutamiento y la Configuración Correcta
Los protocolos de enrutamiento como EIGRP y OSPFv2 desempeñan un papel clave en la gestión de las rutas dentro de las redes y entre diferentes regiones. La correcta configuración de estos protocolos garantiza una comunicación eficiente y sin interrupciones dentro de las redes internas y entre sitios remotos, como es el caso de las conexiones entre Bogotá y Madrid. Estos protocolos deben ser adaptados tanto para IPv4 como para IPv6 para asegurar que ambas pilas de direcciones trabajen de manera fluida.

## Retos del Tunneling
El uso de tunneling para permitir la comunicación de IPv6 sobre IPv4 es una solución útil en escenarios donde no todos los segmentos de la red soportan IPv6. Sin embargo, el proceso de configuración de túneles puede ser complejo y propenso a errores, como se evidenció en este laboratorio. La implementación de RIPng para el enrutamiento a través de túneles IPv6 sobre IPv4 no funcionó como se esperaba debido a errores en la configuración de las interfaces IPv6. Este fallo destaca la importancia de validar cada paso de la configuración para evitar problemas en la conectividad y la comunicación.

## Seguridad en Redes Empresariales
La implementación de medidas de seguridad, como VPN IPsec, es crucial en redes empresariales, especialmente en entornos interconectados globalmente. El uso de VPNs garantiza que la transmisión de datos a través de redes públicas o no confiables sea segura, protegiendo la confidencialidad e integridad de la información. En este laboratorio, se destacó la importancia de integrar servicios de seguridad desde el diseño de la red, con especial atención a las configuraciones de acceso y las ACLs (listas de control de acceso) para gestionar el tráfico.

## Administración y Monitoreo de Activos
La monitoreo remoto de activos se ha convertido en una herramienta esencial en la gestión empresarial moderna. El uso de aplicaciones de seguimiento de activos, como la configurada en este laboratorio, permite a las empresas optimizar sus recursos, mejorar la gestión de inventarios y asegurar que los equipos críticos estén siempre bajo vigilancia. La correcta integración de estas aplicaciones con la red garantiza una comunicación eficiente y en tiempo real para la administración remota.

## Importancia de la Documentación y Validación
La documentación detallada y la validación de configuraciones son fundamentales para garantizar que las redes funcionen correctamente. A pesar de los desafíos encontrados en el laboratorio, la documentación del proceso de configuración y los resultados obtenidos proporcionan una base sólida para futuras mejoras y ajustes en la infraestructura de red.

# Referencias

[1] Juan Manuel Aranda Lopez King, "Basic configuration. Slides". Available: https://www.onenote.com/ [Accessed: 15-Oct-2024]

[2] Cisco Networking Academy, "Networking Courses," [Online]. Available: https://www.netacad.com/courses/networking. [Accessed: 15-Oct-2024].

