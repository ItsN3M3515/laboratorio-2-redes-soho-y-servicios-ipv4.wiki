Segun el objetivo, los materiales y el procedimiento de resolver esa problema son incluidos en este pagina.


***

El desarrollo de redes de comunicación modernas requiere la integración de múltiples tecnologías y conceptos fundamentales que permiten garantizar la conectividad, escalabilidad y eficiencia en la transmisión de datos. En este laboratorio se abordan los principales fundamentos asociados a redes SOHO (Small Office/Home Office), los cuales combinan infraestructuras LAN y WLAN para proporcionar acceso a múltiples dispositivos.

* Las redes LAN (Local Area Network) permiten la interconexión de dispositivos dentro de un área limitada, mientras que las WLAN (Wireless LAN) extienden esta conectividad de forma inalámbrica mediante puntos de acceso. Para optimizar la administración de la red, se emplean las VLANs (Virtual Local Area Networks), que permiten segmentar lógicamente la red en diferentes dominios de broadcast, mejorando la seguridad y el rendimiento.

* El direccionamiento IPv4 es fundamental para la identificación de dispositivos dentro de la red. A través del subneteo, se divide una red en subredes más pequeñas, permitiendo un uso eficiente de las direcciones IP según los requerimientos de cada VLAN.

* En cuanto a los servicios de red, el DHCP (Dynamic Host Configuration Protocol) automatiza la asignación de direcciones IP, el DNS (Domain Name System) permite la resolución de nombres de dominio a direcciones IP, y el NAT (Network Address Translation) facilita la comunicación entre redes privadas y públicas. Adicionalmente, los protocolos de enrutamiento dinámico como OSPF o EIGRP permiten el intercambio eficiente de rutas entre dispositivos de red.

Finalmente, el análisis del flujo de datos se fundamenta en los modelos OSI y TCP/IP, los cuales describen cómo se transmiten los datos a través de la red, permitiendo comprender y diagnosticar el comportamiento de los servicios implementados.

## Procedimiento de Laboratorio de Red SOHO
Para el desarrollo del laboratorio, se siguió una metodología estructurada que permitió diseñar, implementar y validar la red propuesta:

* Diseño del esquema de direccionamiento IPv4: Se elaboró un esquema de subneteo considerando los requerimientos de cada VLAN, asignando el número adecuado de direcciones IP según la cantidad de hosts.

* Construcción de la topología de red: Se implementó la topología lógica en Cisco Packet Tracer, utilizando routers, switches, controladores inalámbricos y puntos de acceso, de acuerdo con la arquitectura propuesta.

* Configuración básica de dispositivos: Se realizaron configuraciones iniciales en routers y switches, incluyendo parámetros básicos de red, interfaces y seguridad.

* Implementación de VLANs: Se crearon y configuraron las VLANs necesarias, asignando los puertos correspondientes y verificando su correcto funcionamiento.

* Configuración de servicios de red: Se implementaron servicios como DHCP, DNS, NAT y servidor HTTP, asegurando su correcta integración dentro de la red.

* Configuración de enrutamiento dinámico: Se configuró un protocolo de enrutamiento (OSPF o EIGRP) para permitir la comunicación entre las diferentes redes.

* Verificación de conectividad: Se realizaron pruebas utilizando herramientas como ping y tracert para validar la comunicación entre dispositivos dentro y fuera de las VLANs.

* Análisis del flujo de datos: Se utilizó el modo simulación de Cisco Packet Tracer para observar el comportamiento de los paquetes y validar el funcionamiento de los servicios.

* Documentación de resultados: Se registraron las configuraciones, pruebas realizadas y evidencias del funcionamiento de la red para su análisis y presentación final.