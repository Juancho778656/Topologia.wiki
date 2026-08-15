Para dar inicio a este apartado, analizamos la forma más adecuada de realizar las conexiones físicas utilizando los componentes seleccionados en la fase previa. Aunque teníamos claridad sobre las uniones principales, evaluamos las directrices necesarias para estructurar el direccionamiento en Cisco Packet Tracer sin requerir configuraciones complejas de consola.

## Proceso de Cableado y Topología

En esta etapa conectamos los dispositivos de acuerdo con la distribución de red establecida para el laboratorio.

<img width="1089" height="547" alt="image" src="https://github.com/user-attachments/assets/f57ccabf-a8a7-4510-bba7-510d7b13a59b" />

## Pasos de conexión:
1. Enlace WAN: Conectamos mediante un cable serial los routers principales con el objeto de nube central (Cloud-PT), simulando los enlaces de larga distancia provistos por un operador de red.

2. Redes Locales (LAN):

* Conectamos los routers con los respectivos switches locales utilizando cables de cobre directos.

* Vinculamos los servidores, el punto de access point y los equipos terminales a sus switches correspondientes mediante cableado estructurado convencional.

## Configuración de Capa 3 y Direccionamiento Lógico
Una vez establecida la conectividad física, procedimos a configurar el direccionamiento IP de las redes extremas:

* Red Doméstica (Familia): Subred 192.168.1.0 (Puerta de enlace predeterminada en el router: 192.168.1.1).

* Red de Servidores: Subred 200.100.50.0 (Puerta de enlace predeterminada en el router: 200.100.50.1).

## Implementación de Servicios (DNS y DHCP)
Para optimizar la gestión del tráfico y evitar comandos complejos de consola, estructuramos servicios gráficos dedicados:

1. Servidor DNS: Configurado en la red de servidores para traducir el dominio principal a la dirección IP del servidor web correspondiente.

<img width="1600" height="841" alt="image" src="https://github.com/user-attachments/assets/bd65ee9c-7f35-4e35-a951-d6305e7ed1e4" />

2. Servidor DHCP: Implementado en la red local para automatizar la entrega de direcciones IP a los dispositivos cableados e inalámbricos.

<img width="1600" height="837" alt="image" src="https://github.com/user-attachments/assets/7fc4b804-1b95-4326-ad2b-43164d8738ad" />

Adicionalmente, se configuró el comportamiento interno de la nube para interconectar los puertos seriales y se establecieron las rutas estáticas y por defecto en los routers para garantizar que los paquetes de datos alcancen su destino correctamente.

<img width="1600" height="842" alt="image" src="https://github.com/user-attachments/assets/9ff2d1a9-1bd7-412d-9663-c8fd2f488fff" />

# Acta 2: Implementación y Configuración
* Fecha: 11 de agosto de 2026

* Lugar: Campus central, Universidad de la Sabana

* Personas implicadas:

1. Juan David Gualteros Plazas

2. Camal Rafael Redondo Nessi

3. Ethian Daniel White Ortiz

## Objetivo del día
Realizar la conexión física de los dispositivos, configurar el direccionamiento IP en Capa 3 y levantar los servicios necesarios (Nube, DNS, DHCP) para permitir la comunicación bidireccional entre ambas redes.

## Registro de actividades

1. Cableado de componentes: Integración de la topología utilizando enlaces seriales para la WAN y cableado de cobre directo para los segmentos LAN.

* Hora: 6:00 PM - 6:40 PM

* Estado: Finalizado

2. Asignación de IPs y despliegue de servidores: Configuración de las direcciones en routers y habilitación de los servidores web, DNS y DHCP para automatizar la red local.

* Hora: 7:00 PM - 8:10 PM

* Estado: Finalizado

3. Configuración de Nube y Rutas: Ajuste del encapsulamiento y las rutas estáticas necesarias en los routers para el reenvío correcto de paquetes.

* Hora: 8:50 PM - 9:30 PM

* Estado: Finalizado

## Decisiones tomadas
* Decisión 1: Uso de servidores gráficos para DHCP y DNS, y configuración de encapsulamiento en la nube.

> Justificación: Simplificar la gestión inicial de servicios mediante interfaces gráficas y asegurar la correcta transmisión de datos a través de la simulación de Internet.

> Aprobado por: Juan David Gualteros Plazas, Camal Rafael Redondo Nessi y Ethian Daniel White Ortiz.

## Novedades
* Novedad 1: Dificultad inicial al modificar la encapsulación de los puertos seriales desde el entorno gráfico de la nube en Packet Tracer.

> Solución: Uso complementario de la interfaz de línea de comandos (CLI) del router aplicando el comando de encapsulamiento correspondiente.

## Pendientes
1. Pruebas finales de conectividad mediante comandos de diagnóstico (ping y pruebas de navegación).

2. Verificación y consolidación de la documentación técnica del laboratorio.