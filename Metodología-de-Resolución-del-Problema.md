## Tabla de Contenido
- [1. Análisis de requerimientos](#1-análisis-de-requerimientos)
- [2. Diseño de la red](#2-diseño-de-la-red)
- [3. Esquema de direccionamiento IPv4](#3-esquema-de-direccionamiento-ipv4)
- [4. Implementación en Cisco Packet Tracer](#4-implementación-en-cisco-packet-tracer)
- [5. Configuración de dispositivos](#5-configuración-de-dispositivos)
- [6. Configuración de servicios de red](#6-configuración-de-servicios-de-red)
- [7. Verificación y pruebas](#7-verificación-y-pruebas)

---

## 1. Análisis de requerimientos

En esta fase se analizaron las necesidades planteadas en la guía del laboratorio, identificando los siguientes elementos clave:

- Implementación de una red SOHO con segmentación mediante VLANs.
- Uso de direccionamiento IPv4 con subneteo adecuado.
- Integración de servicios de red como DHCP, DNS y NAT.
- Conectividad entre redes LAN, WLAN y WAN.
- Implementación de un protocolo de enrutamiento dinámico (OSPF).
- Acceso a un servidor web mediante HTTP usando resolución DNS.

Este análisis permitió definir la estructura general de la red y los dispositivos necesarios para su implementación.

---

## 2. Diseño de la red
<img width="1135" height="554" alt="image" src="https://github.com/user-attachments/assets/a728c4df-6c76-4911-bf32-7013076bf4a1" />

Figura 2. Topología de red implementada en Cisco Packet Tracer, que integra la red SOHO, la red WAN (ISP) y la red de servidores con segmentación mediante VLANs y conectividad inalámbrica.

Se diseñó una topología de red jerárquica que incluye:

- **Red SOHO**: conformada por switches, dispositivos finales y un router principal.
- **Segmentación por VLANs**:
  - VLAN 30: Usuarios
  - VLAN 50: Red inalámbrica (WiFi)
  - VLAN 65: Impresoras
  - VLAN 99: Gestión
- **Red WAN (ISP)**: compuesta por routers intermedios para simular conexión a internet.
- **Red de servidores**: donde se ubican el servidor DNS y el servidor web.

Además, se implementó conectividad inalámbrica mediante un Access Point y un controlador WLC.

---

## 3. Esquema de direccionamiento IPv4

Se realizó el diseño del direccionamiento IPv4 utilizando subneteo, asignando una red específica a cada VLAN según la cantidad de hosts requeridos.

- VLAN 30: 172.24.0.0 /22  
- VLAN 50: 172.24.4.0 /22  
- VLAN 65: 172.24.8.0 /24  
- VLAN 99: 172.24.9.0 /24  

Cada subred cuenta con su respectiva puerta de enlace configurada en el router principal (R_SOHO), permitiendo la comunicación entre VLANs mediante enrutamiento.

---

## 4. Implementación en Cisco Packet Tracer

Se procedió al montaje de la topología en Cisco Packet Tracer, utilizando los siguientes dispositivos:

- Routers Cisco 2811
- Switches Cisco 2960
- Access Point (LAP-3702i)
- Wireless LAN Controller (WLC-3504)
- Servidores (DNS y Web)
- Dispositivos finales (PCs, laptops, smartphones)

Se realizó la interconexión de todos los dispositivos respetando el diseño previamente establecido.

---

## 5. Configuración de dispositivos

### 5.1 Configuración de VLANs
<img width="562" height="235" alt="image" src="https://github.com/user-attachments/assets/eff56bc7-e362-4658-9e6e-646e3a6c1839" />

Figura 3. Configuración de VLANs en el switch mediante el comando show vlan brief, evidenciando la creación de las VLANs 30, 50, 65 y 99.

Se crearon las VLANs en los switches y se asignaron los puertos correspondientes a cada una. Además, se configuraron enlaces troncales para permitir el paso de múltiples VLANs entre switches.

### 5.2 Configuración del Router (Router-on-a-Stick)

Se implementó el enrutamiento inter-VLAN mediante subinterfaces en el router R_SOHO:

- FastEthernet0/0.30 → VLAN 30  
- FastEthernet0/0.50 → VLAN 50  
- FastEthernet0/0.65 → VLAN 65  
- FastEthernet0/0.99 → VLAN 99  

Cada subinterfaz fue configurada con encapsulación dot1Q y su respectiva dirección IP.

### 5.3 Configuración de enrutamiento dinámico

Se configuró el protocolo OSPF en los routers para permitir el intercambio de rutas entre la red SOHO y la red WAN (ISP), garantizando conectividad completa.

---

## 6. Configuración de servicios de red

### 6.1 DHCP

El router R_SOHO fue configurado como servidor DHCP, creando pools de direcciones para cada VLAN, permitiendo la asignación automática de direcciones IP a los dispositivos.

### 6.2 DNS

Se configuró un servidor DNS con la dirección IP 185.190.100.3, encargado de resolver el nombre de dominio configurado (`lg.net`) hacia la dirección del servidor web.

### 6.3 NAT

Se implementó NAT con sobrecarga (PAT) en el router R_SOHO para permitir que los dispositivos de la red interna accedan a redes externas mediante una única dirección IP pública.

### 6.4 HTTP

Se configuró un servidor web accesible mediante el protocolo HTTP (puerto 80), al cual los usuarios pueden acceder utilizando el nombre de dominio proporcionado por el servidor DNS.

---

## 7. Verificación y pruebas

Se realizaron pruebas para validar el correcto funcionamiento de la red:

- Verificación de direccionamiento IP mediante `ipconfig`.
- Pruebas de conectividad usando `ping` entre dispositivos de la misma y diferentes VLANs.
- Acceso al servidor web mediante navegador utilizando el nombre de dominio.
- Validación de resolución DNS.
- Verificación de rutas mediante comandos como `show ip route`.

Los resultados obtenidos confirmaron el correcto funcionamiento de la red y la integración de todos los servicios configurados.