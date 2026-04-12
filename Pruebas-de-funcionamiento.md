## Tabla de Contenido
- [1 Verificación de direccionamiento](#51-verificación-de-direccionamiento)
- [2 Pruebas de conectividad (Ping)](#52-pruebas-de-conectividad-ping)
- [3 Acceso a servicios web](#54-acceso-a-servicios-web)

---

## 1. Verificación de direccionamiento
<img width="438" height="277" alt="image" src="https://github.com/user-attachments/assets/65abecbf-8c9e-4d8c-b9ed-6421e3f52b9d" />

Figura 4. Verificación de la asignación de direcciones IP mediante el comando ipconfig, evidenciando la configuración correcta de IP, máscara de subred y puerta de enlace en un host de la VLAN 30.

Se verificó la correcta asignación de direcciones IP en los dispositivos finales mediante el comando `ipconfig`, confirmando que el servicio DHCP asigna direcciones dentro del rango correspondiente a cada VLAN.

Esta verificación permite asegurar que los dispositivos reciben correctamente su dirección IP, máscara de subred, gateway y servidor DNS.

---

## 2. Pruebas de conectividad (Ping)
<img width="413" height="186" alt="image" src="https://github.com/user-attachments/assets/33cdfb38-fa87-42fe-86dc-e4ce567a4c70" />

Figura 5. Prueba de conectividad mediante el comando ping hacia el dominio lg.net, evidenciando la comunicación exitosa y la resolución de nombres a través del servidor DNS.

Se realizaron pruebas de conectividad utilizando el comando `ping` para validar la comunicación entre dispositivos dentro de la red.

Se verificó:

- Conectividad entre un PC y su puerta de enlace.
- Conectividad entre diferentes dispositivos dentro de la misma VLAN.
- Tiempo de respuesta y ausencia de pérdida de paquetes.

Los resultados obtenidos confirmaron que la comunicación dentro de cada red local es correcta.

---


## 3. Acceso a servicios web
<img width="884" height="680" alt="image" src="https://github.com/user-attachments/assets/fe3fa3ee-0f85-4e8e-a9de-4b2b1e9175c1" />

Figura 6. Acceso al servidor web mediante el dominio lg.net desde un navegador en Cisco Packet Tracer, evidenciando la correcta integración de los servicios DNS y HTTP.

Se verificó el acceso al servidor web desde diferentes dispositivos de la red, utilizando un navegador web.

Las pruebas realizadas evidenciaron que:

- Los usuarios pueden acceder al servidor web mediante el nombre de dominio configurado (`lg.net`).
- La resolución de nombres es realizada correctamente por el servidor DNS.
- La conexión HTTP se establece exitosamente a través del puerto 80.

Esto confirma la correcta integración de los servicios DNS y HTTP dentro de la red.

---

## Conclusión de las pruebas

Las pruebas realizadas demuestran que la red implementada cumple con los requerimientos establecidos, garantizando conectividad, segmentación adecuada y acceso a servicios tanto internos como externos.