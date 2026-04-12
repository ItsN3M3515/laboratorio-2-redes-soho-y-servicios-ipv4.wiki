# Esquema de Direccionamiento IPv4

## Tabla de Contenido
- [1. Introducción](#1-introducción)
- [2. Subneteo de la red](#2-subneteo-de-la-red)
- [3. Asignación por VLAN](#3-asignación-por-vlan)
- [4. Tabla de direccionamiento](#4-tabla-de-direccionamiento)

---

## 1. Introducción

El esquema de direccionamiento IPv4 fue diseñado teniendo en cuenta los requerimientos de cada VLAN, asegurando una asignación eficiente de direcciones IP y permitiendo la escalabilidad de la red.

Se utilizó subneteo para dividir la red principal en múltiples subredes, cada una correspondiente a una VLAN específica, facilitando la segmentación lógica y el control del tráfico.

---

## 2. Subneteo de la red

A partir de la red base asignada, se realizó el subneteo considerando la cantidad de hosts requeridos por cada VLAN.

Las subredes definidas fueron:

| VLAN | Nombre        | Red              | Máscara            | Prefijo | Hosts disponibles |
|------|--------------|------------------|--------------------|--------|------------------|
| 30   | USERS        | 172.24.0.0       | 255.255.252.0      | /22    | 1022             |
| 50   | WIFI         | 172.24.4.0       | 255.255.252.0      | /22    | 1022             |
| 65   | PRINTERS     | 172.24.8.0       | 255.255.255.0      | /24    | 254              |
| 99   | MANAGEMENT   | 172.24.9.0       | 255.255.255.0      | /24    | 254              |

Este esquema permite cumplir con los requerimientos de capacidad de cada VLAN, evitando desperdicio de direcciones IP.

---

## 3. Asignación por VLAN

Cada VLAN cuenta con una puerta de enlace configurada en el router principal (R_SOHO), permitiendo el enrutamiento entre subredes.

| VLAN | Gateway        | Rango de hosts                  | Broadcast       |
|------|---------------|--------------------------------|-----------------|
| 30   | 172.24.0.1    | 172.24.0.2 – 172.24.3.254      | 172.24.3.255    |
| 50   | 172.24.4.1    | 172.24.4.2 – 172.24.7.254      | 172.24.7.255    |
| 65   | 172.24.8.1    | 172.24.8.2 – 172.24.8.254      | 172.24.8.255    |
| 99   | 172.24.9.1    | 172.24.9.2 – 172.24.9.254      | 172.24.9.255    |

Las direcciones IP son asignadas dinámicamente mediante el servicio DHCP configurado en el router.

---

## 4. Tabla de direccionamiento

A continuación se muestra una tabla representativa de la asignación de direcciones IP en la red:

| Dispositivo        | VLAN | Dirección IP     | Gateway        | Método   |
|-------------------|------|------------------|---------------|----------|
| PC Usuario        | 30   | 172.24.0.11      | 172.24.0.1    | DHCP     |
| Laptop WiFi       | 50   | 172.24.4.X       | 172.24.4.1    | DHCP     |
| Impresora         | 65   | 172.24.8.X       | 172.24.8.1    | DHCP     |
| Switch (Gestión)  | 99   | 172.24.9.X       | 172.24.9.1    | Estática |
| DNS Server        | -    | 185.190.100.3    | 185.190.100.1 | Estática |
| Router R_SOHO     | -    | Interfaces varias| -             | Estática |

Para validar la correcta asignación de direcciones IP mediante DHCP, se realizó la verificación en un equipo de usuario:

<img width="436" height="281" alt="image" src="https://github.com/user-attachments/assets/192c3252-3589-4a35-a2ac-576aab6f752e" />

Figura 1. Asignación de dirección IP mediante DHCP en un host de la VLAN 30.

---

## Conclusión del direccionamiento

El esquema de direccionamiento implementado permite una correcta segmentación de la red, optimiza el uso de direcciones IP y facilita la comunicación entre dispositivos mediante el uso de enrutamiento inter-VLAN.

Además, la integración del servicio DHCP automatiza la asignación de direcciones, reduciendo errores de configuración y mejorando la eficiencia operativa de la red.