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

# Referencias

[1] Juan Manuel Aranda Lopez King, "Basic configuration. Slides". Available: https://www.onenote.com/ [Accessed: 15-Oct-2024]

[2] Cisco Networking Academy, "Networking Courses," [Online]. Available: https://www.netacad.com/courses/networking. [Accessed: 15-Oct-2024].

