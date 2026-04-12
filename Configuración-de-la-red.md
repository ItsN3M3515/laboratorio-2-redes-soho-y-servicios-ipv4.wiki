## Tabla de Contenido
- [4.1 Configuración de VLANs](#41-configuración-de-vlans)
- [4.2 Configuración del Router (Router-on-a-Stick)](#42-configuración-del-router-router-on-a-stick)
- [4.3 Configuración del enrutamiento dinámico](#43-configuración-del-enrutamiento-dinámico)
- [4.4 Configuración de acceso remoto](#44-configuración-de-acceso-remoto)

---

## 4.1 Configuración de VLANs

Se realizó la creación de VLANs en los switches de la red, con el fin de segmentar el tráfico y mejorar la organización lógica de la infraestructura.

Las VLANs configuradas fueron:

<img width="564" height="117" alt="image" src="https://github.com/user-attachments/assets/ef50210f-92b6-42a6-a892-8275c4a09b4c" />

- VLAN 30: Usuarios  
- VLAN 50: Red inalámbrica (WiFi)  
- VLAN 65: Impresoras  
- VLAN 99: Gestión  

Posteriormente, se asignaron los puertos correspondientes a cada VLAN en los switches de acceso. Asimismo, se configuraron enlaces troncales (trunk) entre switches para permitir el transporte de múltiples VLANs a través de un mismo enlace físico.

---

## 4.2 Configuración del Router (Router-on-a-Stick)

Para permitir la comunicación entre VLANs, se implementó el método de enrutamiento conocido como **Router-on-a-Stick**, mediante la creación de subinterfaces en el router R_SOHO.

Cada subinterfaz fue configurada con encapsulación IEEE 802.1Q y una dirección IP que actúa como puerta de enlace para su respectiva VLAN:

- FastEthernet0/0.30 → VLAN 30 → 172.24.0.1  
- FastEthernet0/0.50 → VLAN 50 → 172.24.4.1  
- FastEthernet0/0.65 → VLAN 65 → 172.24.8.1  
- FastEthernet0/0.99 → VLAN 99 → 172.24.9.1  

Además, se definieron las interfaces internas (`ip nat inside`) para permitir la posterior traducción de direcciones.

---

## 4.3 Configuración del enrutamiento dinámico

Se implementó el protocolo de enrutamiento dinámico **OSPF (Open Shortest Path First)** en los routers de la red, permitiendo el intercambio automático de rutas entre la red SOHO y la red WAN (ISP).

Gracias a OSPF, el router R_SOHO puede aprender y anunciar redes de forma eficiente, garantizando la conectividad entre las diferentes subredes internas y externas.

Este protocolo fue seleccionado debido a su eficiencia, rápida convergencia y soporte para redes de mayor escala en comparación con otros protocolos como RIP.

---

## 4.4 Configuración de acceso remoto

Se configuró el acceso remoto al router mediante el protocolo Telnet, permitiendo la administración del dispositivo desde otros equipos de la red.

Para ello, se habilitaron las líneas VTY y se estableció autenticación mediante contraseña, garantizando el acceso controlado al equipo.

Esta configuración permite realizar tareas de monitoreo y administración sin necesidad de acceso físico al dispositivo.

## Configuración de DHCP

El router R_SOHO fue configurado como servidor DHCP, creando pools de direcciones para cada VLAN. Esto permite la asignación automática de direcciones IP a los dispositivos finales.

<img width="344" height="353" alt="image" src="https://github.com/user-attachments/assets/1d2609c7-489c-4ea5-a8ea-35b463d07b22" />
