## Tabla de Contenido
- [7.1 Retos encontrados](#71-retos-encontrados)
- [7.2 Alternativas de implementación](#72-alternativas-de-implementación)

---

## 7.1 Retos encontrados

Durante el desarrollo del laboratorio se presentaron diversos retos técnicos relacionados con la correcta integración de los componentes de red y servicios.

Uno de los principales desafíos fue la correcta configuración del enrutamiento inter-VLAN mediante Router-on-a-Stick, ya que requiere una adecuada asociación entre VLANs, subinterfaces y enlaces troncales. Un error en la encapsulación o en la asignación de direcciones IP puede impedir la comunicación entre redes.

Asimismo, la configuración de servicios como DHCP, DNS y NAT implicó asegurar la coherencia entre parámetros como direcciones IP, gateways y servidores, ya que una configuración incorrecta puede afectar múltiples dispositivos simultáneamente.

Otro reto importante fue garantizar la conectividad entre la red interna (SOHO) y la red externa (ISP), lo cual depende de una correcta implementación del enrutamiento dinámico (OSPF) y de la traducción de direcciones (NAT).

---

## 7.2 Alternativas de implementación

Aunque la solución implementada cumple con los requerimientos del laboratorio, existen diversas alternativas que podrían haberse utilizado para el diseño de la red:

### Enrutamiento inter-VLAN mediante switch capa 3

En lugar de utilizar Router-on-a-Stick, se podría haber implementado un switch de capa 3 para realizar el enrutamiento entre VLANs. Esta solución ofrece mayor rendimiento, ya que evita el envío de todo el tráfico al router y reduce la latencia en la red.

---

### Uso de direcciones IP estáticas

Otra alternativa sería la asignación manual de direcciones IP a los dispositivos, en lugar de utilizar DHCP. Aunque esto brinda mayor control, resulta menos escalable y aumenta la probabilidad de errores de configuración en redes grandes.

---

### Implementación de otros protocolos de enrutamiento

En lugar de OSPF, se podría haber utilizado EIGRP como protocolo de enrutamiento dinámico. Este protocolo también ofrece rápida convergencia y es más sencillo de configurar en entornos Cisco, aunque OSPF es más estándar y ampliamente utilizado.

---

### Segmentación adicional de la red

La red podría segmentarse aún más mediante la creación de VLANs adicionales para diferentes tipos de usuarios o servicios, mejorando la seguridad y el control del tráfico.

---

### Uso de ACLs (Listas de Control de Acceso)

Se podrían implementar listas de control de acceso (ACLs) para restringir el tráfico entre VLANs, permitiendo únicamente la comunicación necesaria y aumentando la seguridad de la red.

---

## Conclusión

Las alternativas presentadas demuestran que existen múltiples formas de implementar una red con características similares. La solución adoptada en este laboratorio equilibra simplicidad, funcionalidad y cumplimiento de los requerimientos, aunque puede ser optimizada dependiendo del contexto y necesidades específicas.