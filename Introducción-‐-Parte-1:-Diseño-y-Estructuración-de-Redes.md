En este primer acercamiento, nuestro equipo buscó entender en profundidad qué elementos necesitamos para poder realizar la comunicación entre redes, abarcando tanto el entorno residencial como el de un servidor centralizado.

Nuestra aproximación inicial consistió en analizar cómo está estructurada una red de tipo LAN (enfocada en un entorno doméstico o SOHO) frente a una red de tipo empresarial o de servidores. A partir de lo aprendido en nuestras clases y en el curso de Cisco Packet Tracer, identificamos los requerimientos iniciales del problema enfocándonos exclusivamente en el diseño lógico y la selección de componentes físicos elementales:

1. Router

2. Switch

3. Punto de acceso (Access Point)

Estos tres elementos nos ayudan a conectar los dispositivos de la red y a comprender el flujo y manejo de datos bajo los modelos de referencia OSI y TCP/IP. Durante el análisis, destacamos la importancia de tres capas fundamentales:

* Capa 3 (Capa de Red - Direcciones Lógicas): Es la base del enrutamiento y del flujo de datos. Aquí se gestionan las direcciones IP de origen y destino para permitir la comunicación entre diferentes subredes.

* Capa 2 (Capa de Enlace de Datos - Direcciones Físicas): Es donde se incorporan las direcciones MAC para identificar de manera única el hardware de cada dispositivo, facilitando la transmisión de tramas locales y el control de acceso al medio.

* Capa 1 (Capa Física): Representa las señales eléctricas, ópticas o inalámbricas por las cuales viajan los bits de información a través del medio de transmisión físico.

Una vez encontrados los datos clave, procedimos a incorporar cada componente en nuestra hoja de trabajo de Packet Tracer, identificando factores como computadoras de escritorio, computadoras portátiles, dispositivos móviles y servidores.

# Acta 1: Definición

* Fecha: 14 de agosto de 2026

* Lugar: Laboratorio de Ingeniería, Universidad de la Sabana

* Personas implicadas:

1. Juan David Gualteros Plazas

2. Camal Rafael Redondo Nessi

3. Ethian Daniel White Ortiz


## Objetivo del día

Establecer la base lógica de la topología de red, definiendo los componentes necesarios según los requerimientos del escenario y estructurando la jerarquía de conexión entre los dispositivos finales y el servidor.

## Registro de actividades
1. Análisis de requerimientos y herramientas: Evaluación de los componentes de red necesarios (Router, Switch, AP) y exploración de las herramientas de simulación para asegurar compatibilidad con los protocolos de comunicación.

* Hora: 8:00 AM - 10:30 AM

* Estado: Finalizado

2. Diseño de arquitectura y segmentación: Implementación del diseño lógico en la herramienta, enfocándonos en la diferenciación entre redes SOHO y empresariales para asegurar una estructura escalable.

* Hora: 10:30 AM - 1:00 PM

* Estado: Finalizado

## Decisiones tomadas
* Decisión 1: Estandarización de la estructura de red.

> Justificación: Se acordó una segmentación lógica para facilitar la gestión del direccionamiento IP y mejorar la visibilidad de los datos en el flujo de la topología.

> Aprobado por: Juan David Gualteros Plazas, Camal Rafael Redondo Nessi y Ethian Daniel White Ortiz.

## Novedades
Novedad 1: Identificación de posibles conflictos en la asignación de protocolos de comunicación para la interacción servidor-cliente.

Solución: Revisión colaborativa de la documentación técnica y consulta de lecturas de la asignatura para ajustar la configuración de red.

## Pendientes
1. Finalizar el tendido lógico y físico de los componentes.

2. Ejecutar la configuración de direccionamiento IP (IPv4).

3. Realizar las pruebas de conectividad (ping) y validación de servicios.