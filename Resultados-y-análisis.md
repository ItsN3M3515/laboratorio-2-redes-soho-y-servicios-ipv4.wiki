## Tabla de Contenido
- [6.1 Análisis del flujo de datos](#61-análisis-del-flujo-de-datos)
- [6.2 Funcionamiento de los servicios de red](#62-funcionamiento-de-los-servicios-de-red)

---

## 6.1 Análisis del flujo de datos

El flujo de datos en la red implementada se evaluó mediante pruebas de conectividad entre dispositivos pertenecientes a diferentes VLANs y hacia los servidores ubicados en la red externa.

Cuando un dispositivo de la VLAN 30 (usuarios) envía un paquete hacia otro dispositivo en una VLAN distinta, el tráfico sigue el siguiente recorrido:

1. El host genera el paquete IP y lo envía hacia su puerta de enlace (gateway), configurada como la dirección IP de la subinterfaz correspondiente en el router R_SOHO.
2. El switch de acceso reenvía el tráfico a través de un enlace troncal hacia el router.
3. El router R_SOHO recibe el paquete en la subinterfaz correspondiente, analiza la dirección de destino y determina la ruta adecuada mediante su tabla de enrutamiento.
4. El paquete es reenviado a la subinterfaz correspondiente a la VLAN de destino.
5. Finalmente, el switch entrega el paquete al dispositivo destino.

Este proceso demuestra el correcto funcionamiento del enrutamiento inter-VLAN mediante la técnica Router-on-a-Stick.

Adicionalmente, cuando el tráfico está dirigido hacia redes externas (como los servidores), el paquete sigue un flujo adicional:

1. El router R_SOHO aplica NAT (PAT), traduciendo la dirección IP privada del host a una dirección IP pública.
2. El paquete es enviado hacia la red WAN (ISP) a través de la interfaz serial.
3. El tráfico es encaminado a través de los routers intermedios hasta alcanzar la red de servidores.
4. La respuesta sigue el camino inverso, siendo nuevamente traducida por NAT antes de llegar al host original.

Este comportamiento evidencia la correcta integración entre la red local y la red WAN.

---

## 6.2 Funcionamiento de los servicios de red

### DHCP

El servicio DHCP, configurado en el router R_SOHO, permitió la asignación automática de direcciones IP a los dispositivos finales en cada VLAN.

Se verificó que los hosts reciben correctamente:
- Dirección IP
- Máscara de subred
- Puerta de enlace
- Servidor DNS

Esto garantiza una configuración eficiente y evita errores manuales en la asignación de direcciones.

---

### DNS

El servidor DNS configurado con la dirección IP 185.190.100.3 permitió la resolución de nombres de dominio hacia direcciones IP.

Los dispositivos de la red lograron acceder al servidor web utilizando el dominio configurado (`lg.net`), lo que confirma el correcto funcionamiento del servicio de resolución de nombres.

---

### NAT

Se implementó NAT con sobrecarga (PAT) en el router R_SOHO, permitiendo que múltiples dispositivos de la red interna accedan a redes externas utilizando una única dirección IP pública.

El uso de NAT permitió:
- Ocultar las direcciones IP privadas
- Optimizar el uso de direcciones públicas
- Permitir la comunicación con redes externas

---

### HTTP

El servidor web configurado permitió el acceso a contenido mediante el protocolo HTTP (puerto 80).

Se verificó que los usuarios pueden acceder a la página web desde diferentes VLANs, lo que demuestra la correcta integración entre:
- DNS (resolución de nombre)
- Routing (transporte del tráfico)
- HTTP (servicio web)

---

## Conclusión del análisis

Los resultados obtenidos evidencian que la red implementada cumple con todos los requerimientos planteados, garantizando una correcta segmentación, comunicación entre VLANs, acceso a servicios y conectividad hacia redes externas.

La integración de protocolos y servicios como OSPF, DHCP, DNS, NAT y HTTP permite el funcionamiento eficiente y escalable de la red.