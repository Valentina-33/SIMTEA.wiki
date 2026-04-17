Existen 3 componentes fundamentales dentro de nuestro proyecto, estos definen la base del porqué y del flujo arquitectónico:

* **Actores:** quién interactúa con el sistema.
* **Eventos:** qué cosas ocurren en el sistema.
* **Tópicos:** por dónde viajan esos eventos.

Empezando por quienes son la razón de ser del proyecto:

1. **Actores del sistema**

1.1 Actores humanos.
> **Pasajero.** Persona propietaria de la maleta, asociada al proceso de check-in, transporte y entrega del equipaje.

> **Operador de check-in.** Encargado de registrar la maleta en el sistema al inicio del recorrido aeroportuario.

> **Operador de manejo de equipaje.** Encargado del transporte físico de la maleta dentro del aeropuerto.

> **Personal de seguridad.** Actor responsable de atender alertas de seguridad generadas por el sistema ante posibles anomalías o riesgos altos.

> **Administrador del sistema.** Usuario encargado de supervisar el funcionamiento del sistema, consultar históricos y verificar incidencias.

1.2. Sistemas externos.

> **Sistema de rastero.** Conjunto de dispositivos o módulos que reportan eventos de ubicación y tránsito de la maleta dentro del aeropuerto.

> **Sistema de inspección de seguridad.** Módulo encargado de generar eventos relacionados con revisión, escaneo y evaluación de riesgo del equipaje.

> **Sistema analítico de procesamiento.** Componente que consume los eventos generados, analiza el flujo de las maletas, detecta anomalías y produce nuevas alertas o resultados analíticos.

1.3. Componentes internos del sistema. 
> **Motor analítico de procesamiento.** Procesa eventos en streaming y batch para detectar anomalías y generar alertas.
 
---
2. **Eventos del sistema.**

Los eventos del sistema representan hechos relevantes que ocurren durante el ciclo de vida de una maleta dentro del aeropuerto. Estos eventos son generados por actores humanos, sistemas externos o componentes internos, y constituyen la base de la arquitectura orientada por eventos del proyecto.
Cada evento permite registrar cambios de estado, actualizaciones de ubicación, resultados de inspección, niveles de riesgo y alertas operativas o de seguridad.


ID | Evento | Descripción | Origen | Tipo | Consumidor principal
-- | -- | -- | -- | -- | --
EVT-01 | Maleta registrada | Se genera cuando una maleta es registrada en el proceso de check-in y queda asociada a un pasajero y a un vuelo. | Check-in | Operacional | Sistema analítico / Base de datos
EVT-02 | Maleta etiquetada | Se produce cuando la maleta recibe su identificador único de rastreo. | Check-in | Operacional | Sistema de rastreo / Base de datos
EVT-03 | Maleta ingresó a banda | Indica que la maleta entró al sistema interno de transporte del aeropuerto. | Manejo de equipaje / rastreo | Trazabilidad | Sistema analítico
EVT-04 | Ubicación actualizada | Se genera cada vez que la maleta pasa por un punto de control o zona del aeropuerto. | Sistema de rastreo | Trazabilidad | Sistema analítico / Persistencia
EVT-05 | Maleta enviada a inspección | Se produce cuando el sistema o el flujo operativo dirige la maleta a revisión de seguridad. | Sistema de seguridad / reglas | Seguridad | Sistema de inspección / Sistema analítico
EVT-06 | Escaneo completado | Indica que la maleta fue analizada por el sistema de inspección. | Sistema de inspección | Seguridad | Sistema analítico
EVT-07 | Riesgo detectado | Se genera cuando una regla de análisis identifica un nivel de riesgo relevante sobre una maleta. | Motor analítico | Seguridad | Sistema de alertas
EVT-08 | Anomalía detectada | Se produce cuando el sistema identifica comportamientos no esperados, como retrasos o rutas atípicas. | Motor analítico | Analítico | Sistema de alertas / Persistencia
EVT-09 | Alerta generada | Evento emitido cuando el sistema notifica una situación que requiere atención de seguridad o monitoreo. | Motor analítico | Seguridad | Personal de seguridad / Sistema de monitoreo
EVT-10 | Maleta aprobada | Indica que la maleta superó el proceso de inspección sin hallazgos críticos. | Sistema de inspección | Seguridad | Sistema de rastreo / Base de datos
EVT-11 | Maleta cargada al vuelo | Se genera cuando la maleta es cargada al avión correspondiente. | Manejo de equipaje | Trazabilidad | Sistema de rastreo / Base de datos
EVT-12 | Maleta llegada a destino | Indica que la maleta arribó al aeropuerto de destino. | Sistema de rastreo / operación | Trazabilidad | Sistema analítico / Base de datos
EVT-13 | Maleta entregada | Se genera cuando la maleta es retirada o entregada al pasajero. | Operación de equipaje | Cierre | Base de datos / Sistema analítico
EVT-14 | Evento persistido | Confirma que el evento fue almacenado para consulta histórica o procesamiento batch. | Persistencia | Analítico | Módulo batch

---
3. **Tópicos.**

En el sistema propuesto, los tópicos de mensajería representan los canales a través de los cuales se transmiten los eventos generados por los distintos componentes. Estos tópicos permiten desacoplar los productores y consumidores, facilitando una arquitectura distribuida, escalable y basada en eventos.

Cada tópico agrupa eventos relacionados con una etapa o propósito específico dentro del flujo de gestión de equipajes, permitiendo su procesamiento en tiempo real (streaming) y su posterior análisis en procesos batch.

Con esta agrupación de eventos, no manejamos un tópico por evento sino por tipo de flujo para reducir la complejidad, mejorar la escalabilidad y asemejarlo a lo que se hace en sistemas reales.


ID | Tópico | Descripción | Productores | Consumidores | Eventos asociados
-- | -- | -- | -- | -- | --
TOP-01 | maleta-checkin | Canal donde se publican los eventos iniciales del registro de la maleta. | Sistema de check-in | Sistema analítico / Base de datos | Maleta registrada, Maleta etiquetada
TOP-02 | maleta-trazabilidad | Canal principal para el seguimiento del recorrido de la maleta dentro del aeropuerto. | Sistema de rastreo / Manejo de equipaje | Sistema analítico / Persistencia | Maleta ingresó a banda, Ubicación actualizada, Maleta cargada al vuelo, Maleta llegada a destino, Maleta entregada
TOP-03 | maleta-seguridad | Canal que agrupa eventos relacionados con inspección y evaluación de riesgo. | Sistema de inspección / Reglas del sistema | Sistema analítico / Motor de detección | Maleta enviada a inspección, Escaneo completado, Maleta aprobada
TOP-04 | maleta-analitica | Canal donde el sistema publica resultados derivados del análisis de datos. | Motor analítico | Sistema de alertas / Persistencia | Riesgo detectado, Anomalía detectada
TOP-05 | maleta-alertas | Canal de salida para eventos críticos que requieren atención inmediata. | Motor analítico | Personal de seguridad / Sistema de monitoreo | Alerta generada
TOP-06 | maleta-historico | Canal utilizado para almacenamiento y procesamiento batch de eventos. | Sistema analítico / Persistencia | Módulo batch | Evento persistido
