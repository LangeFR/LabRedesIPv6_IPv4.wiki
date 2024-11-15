## 1. Esquema de direccionamiento IPv6 e IPv4
![image](https://github.com/user-attachments/assets/4c9c543f-6f53-43e0-aa15-95479b4b572e)

## 2. Topología de red
![image](https://github.com/user-attachments/assets/4b8b27af-0fb1-4cc3-a573-746f6168bddc)

## [3. Servicios de red requeridos](https://github.com/LangeFR/LabRedesIPv6_IPv4/wiki#configuracion-de-los-dispositivos-y-las-redes)


## 4. Configuracion ACL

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

## 7. SNMP

## 8. Servicios Adicionales

Durante el desarrollo del laboratorio, no fue necesario configurar o utilizar servicios adicionales más allá de los requeridos inicialmente. Todos los objetivos fueron alcanzados utilizando únicamente las funcionalidades especificadas en el diseño, como VLANs, DHCP, DNS y los protocolos de enrutamiento.


## 9. App
