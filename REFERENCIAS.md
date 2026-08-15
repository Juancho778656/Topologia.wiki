
[1] A. S. Tanenbaum and D. J. Wetherall, *Computer Networks*, 5th ed. Upper Saddle River, NJ, USA: Pearson, 2010. Este texto fundamental fue consultado para comprender los principios teóricos del modelo de interconexión de sistemas abiertos (OSI), la arquitectura en capas y los mecanismos de encapsulación de datos utilizados durante las pruebas de simulación de tráfico en la red.

[2] J. F. Kurose and K. W. Ross, *Computer Networking: A Top-Down Approach*, 7th ed. Boston, MA, USA: Pearson, 2017. Esta obra sirvió como referencia metodológica principal para el análisis del direccionamiento IP, el funcionamiento de los protocolos de capa de red y transporte, y la gestión de servicios distribuidos como DNS y DHCP implementados en la topología.

[3] Cisco Systems, *IP Addressing: ARP Configuration Guide, Cisco IOS Release 12.4*, Cisco Documentation, 2011. [Online]. Available: [https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_arp/configuration/12-4/arp-12-4-book/arp-config-arp.html](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_arp/configuration/12-4/arp-12-4-book/arp-config-arp.html). Documentación técnica oficial utilizada para analizar el comportamiento y la resolución del protocolo de resolución de direcciones (ARP) durante la validación inicial de la conectividad mediante comandos ping.

[4] Anthropic, *Claude: Conversational AI Assistant*, Model version 3.5 Sonnet, 2026. Herramienta de inteligencia artificial avanzada utilizada como apoyo en la estructuración conceptual, la redacción técnica, la organización modular de los apartados del informe y la síntesis de los resultados obtenidos en la plataforma de simulación.

# Transcripción — Fase de configuración y diagnóstico

**Herramienta de IA consultada:** Claude (Anthropic)
**Alcance de esta transcripción:** cubre la fase de configuración de dispositivos y el diagnóstico del problema de conectividad a través del objeto Cloud-PT.

---

### Consulta 1 — Configuración de la interfaz del router

**Estudiante:** En esta parte del Gig0/0/0 del ISR4321, ¿qué debería poner y dónde?

**IA:** Indicó que en el campo IPv4 Address debía escribirse 192.168.1.1 y en Subnet Mask 255.255.255.0, correspondientes a la interfaz hacia el switch (LAN), y que debía repetirse el proceso en la interfaz hacia el Cloud con la dirección 200.100.10.1 y máscara 255.255.255.252. Recomendó verificar previamente en la pestaña Physical qué cable estaba conectado a cuál puerto, ya que el orden de las interfaces no siempre coincide con lo esperado.

---

### Consulta 2 — Configuración IP del servidor

**Estudiante:** En esta parte del servidor, ¿qué debería poner?

**IA:** Indicó los siguientes valores en Desktop > IP Configuration, modo Static: IPv4 Address 200.100.10.2, Subnet Mask 255.255.255.252, Default Gateway 200.100.10.1 y DNS Server 200.100.10.2, aclarando que el servidor se apunta a sí mismo como DNS porque él mismo prestará ese servicio.

---

### Consulta 3 — Activación del servicio DHCP

**Estudiante:** ¿Dónde es que activo el servicio DHCP?

**IA:** Explicó que en el router ISR4321 no existe una pestaña gráfica para DHCP, a diferencia del Server-PT o el WRT300N, por lo que debe configurarse por CLI. Proporcionó los comandos correspondientes para crear el pool de direcciones, definir el gateway por defecto, el servidor DNS y excluir la dirección del propio router.

---

### Consulta 4 — Configuración del servicio DNS

**Estudiante:** Aquí (en Services > DNS del servidor), ¿qué es lo que debería hacer ahora?

**IA:** Indicó llenar el campo Name con netflix.com, dejar el tipo en A Record, escribir 200.100.10.2 en el campo Address y hacer clic en Add. Señaló que después debía activarse también el servicio HTTP para que el servidor tuviera contenido web que entregar.

---

### Consulta 5 — Ruta estática

**Estudiante:** ¿Cómo hago para configurar la ruta de retorno?

**IA:** Explicó el comando de ruta estática por defecto y su significado (dirigir hacia el servidor todo el tráfico cuyo destino el router no conozca). Aclaró honestamente que, dada la topología en línea sin bifurcaciones, esa ruta probablemente no era estrictamente necesaria porque el router ya conocía la red por estar directamente conectado, pero que servía como buena práctica y como material para explicar el concepto de enrutamiento estático en la documentación.

---

### Consulta 6 — Primer resultado fallido de conectividad

**Estudiante:** Hice el ping y el resultado fue "Request timed out" en los cuatro paquetes, y el ping a netflix.com dice que no encuentra el host.

**IA:** Señaló que el fallo total indicaba un corte en la ruta y que el error de DNS era consecuencia del mismo problema, no una causa independiente. Propuso un diagnóstico escalonado: verificar la IP del PC, revisar el estado de las interfaces del router, hacer ping desde el propio router al servidor para aislar el tramo, y revisar la configuración de la nube.

---

### Consulta 7 — Detección de la causa parcial en el PC

**Estudiante:** Esto es lo que aparece en IP Configuration del PC (campos vacíos en modo Static).

**IA:** Identificó que el PC estaba en modo Static sin dirección asignada, por lo que no podía comunicarse. Ofreció dos alternativas: activar DHCP si el pool del router ya estaba configurado, o asignar una dirección fija manualmente. Al activar DHCP los campos se llenaron automáticamente, confirmando que el servidor DHCP funcionaba.

---

### Consulta 8 — Aislamiento del tramo con falla

**Estudiante:** Hice ping desde el propio router al servidor y la respuesta fue "Success rate is 0 percent (0/5)".

**IA:** Concluyó que el corte estaba confirmado en el tramo Router–Nube–Servidor, descartando el PC y el switch. Solicitó ejecutar `show ip interface brief` para verificar el estado real de las interfaces.

---

### Consulta 9 — Verificación de interfaces y tabla ARP

**Estudiante:** (Se comparte la salida de `show ip interface brief` y de `show arp`).

**IA:** Confirmó que ambas interfaces del router tenían dirección IP asignada y estado up/up, descartando error de configuración en el router. Al revisar la tabla ARP observó que no existía ninguna entrada para la dirección del servidor, lo que confirmaba que el servidor nunca recibía las solicitudes, ni siquiera a nivel de capa 2.

---

### Consulta 10 — Búsqueda del mapeo de puertos en la nube

**Estudiante:** Necesito que me expliques más a detalle cómo hacer el mapeo de puertos en la nube.

**IA:** Propuso inicialmente buscar una sección de mapeo de puertos Ethernet en la configuración del Cloud-PT. Esta hipótesis resultó **incorrecta**: al revisar las tres secciones disponibles (Frame Relay, DSL y Cable) se comprobó que ninguna permitía vincular dos puertos Ethernet entre sí, ya que cada una tiene un lado fijo a un tipo de puerto específico (Serial, Modem y Coaxial respectivamente). La IA reconoció el error de diagnóstico a partir de las capturas aportadas por el estudiante.

---

### Consulta 11 — Prueba de aislamiento con conexión directa

**Estudiante:** (Se realiza la prueba de conectar el router directamente al servidor, omitiendo la nube). El ping devuelve "Success rate is 80 percent (4/5)".

**IA:** Confirmó que el problema estaba aislado en el objeto Cloud-PT, dado que la misma configuración funcionaba sin él. Aclaró que la pérdida del primer paquete era normal y correspondía a la resolución ARP inicial.

---

### Consulta 12 — Consulta clave: necesidad de un dispositivo de conversión

**Estudiante:** Si el problema es que entonces no puede hacer la conversión entre las dos tecnologías porque no agregamos otro dispositivo que haga esa conversión, ¿no es posible?

**IA:** Ante esta hipótesis planteada por el estudiante, la IA realizó una búsqueda en fuentes técnicas externas y confirmó que la intuición era correcta. Citando documentación especializada, explicó que las interfaces DSL o Cablemodem del objeto nube en Packet Tracer solo pueden corresponderse con interfaces Ethernet, nunca Ethernet contra Ethernet, y que la configuración de cada puerto Ethernet de la nube consiste en definir a qué red de proveedor atiende (DSL o Cablemodem). Indicó por tanto la necesidad de incorporar un módem DSL como dispositivo intermediario entre el router y la nube, detallando el esquema de conexión y el mapeo requerido en la configuración de la nube.

---

### Consulta 13 — Verificación de la solución

**Estudiante:** Ya conecté el módem. Al inicio lo probé con el Ethernet6 y no funcionó, entonces cambié en la pestaña DSL a Ethernet8 y el ping ya es exitoso desde el router.

**IA:** Confirmó el resultado y destacó un dato técnico relevante: el tiempo de ida y vuelta pasó de valores cercanos a 0 ms (conexión directa) a un rango de 55 a 69 ms, lo cual evidencia la latencia introducida por la simulación del enlace del proveedor de servicios. El ajuste del mapeo a Ethernet8 fue una corrección aportada por el estudiante al verificar el puerto real donde estaba conectado el servidor.

---

### Consulta 14 — Fallo de resolución DNS en dispositivos inalámbricos

**Estudiante:** En el PC funciona perfectamente. En el smartphone el ping a la IP sí responde, pero el ping a netflix.com dice que no encuentra el host y el navegador se queda en blanco.

**IA:** Identificó que el problema era exclusivamente de DNS, dado que la conectividad IP funcionaba. Planteó como hipótesis que el WRT300N conservara su red por defecto (192.168.0.x), distinta a la LAN del proyecto, lo cual se confirmó al revisar su configuración: el campo Router IP mantenía la dirección 192.168.0.1. Indicó cambiarlo a 192.168.1.2 y mantener su servidor DHCP deshabilitado para que el router ISR4321 fuera el único asignador de direcciones y parámetros DNS.

---

### Consulta 15 — Enlace inactivo tras el cambio

**Estudiante:** Conecté el cable del wireless al switch en un puerto que no fuera el de Internet, y ahora ni siquiera el ping responde.

**IA:** Explicó que la conexión entre dos dispositivos de conmutación requiere cable de cobre cruzado (crossover) en lugar de directo, y recomendó esperar el tiempo de convergencia del protocolo spanning-tree antes de probar. Tras aplicar el cambio de cable, la red quedó operativa de extremo a extremo.

---

## Validación de las respuestas de la IA

Todas las indicaciones recibidas fueron validadas empíricamente: cada instrucción se aplicó directamente en Cisco Packet Tracer y se comprobó su efecto mediante los comandos de diagnóstico `ping`, `show ip interface brief` y `show arp`, así como mediante la observación del estado de los enlaces en la interfaz gráfica.

Durante el proceso, al menos una hipótesis inicial de la IA resultó incorrecta (la existencia de una opción de mapeo Ethernet-Ethernet en el objeto Cloud-PT) y fue descartada por el equipo mediante la revisión directa de las tres secciones de configuración disponibles en la herramienta. La causa raíz real se identificó a partir de una hipótesis planteada por el propio equipo (la necesidad de un dispositivo de conversión de tecnología), que posteriormente fue verificada contra fuentes técnicas externas antes de aplicarse.
