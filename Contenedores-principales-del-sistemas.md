>**1. Módulo de captura de eventos**

Componente encargado de generar o recibir los eventos iniciales asociados al flujo de las maletas, como registro, etiquetado, cambios de ubicación, ingreso a inspección y actualizaciones operativas.

>**2. Broker de mensajería**

Infraestructura encargada de gestionar los tópicos del sistema y transportar los eventos entre productores y consumidores. Este componente constituye el núcleo de la arquitectura orientada por eventos.

>**3. Módulo de procesamiento en tiempo real**

Componente responsable de consumir eventos desde los tópicos y ejecutar análisis en streaming para actualizar estados, identificar anomalías y procesar reglas de seguridad en tiempo real.

>**4. Módulo de detección de riesgo y alertas**

Componente encargado de evaluar condiciones de riesgo o comportamientos anómalos, y generar alertas cuando se detectan situaciones que requieren atención de seguridad o monitoreo especial.

>**5. Módulo de persistencia**

Componente responsable de almacenar el estado actual de las maletas, el historial de eventos, las alertas generadas y la información necesaria para consultas posteriores o procesamiento batch.

>**6. Módulo de procesamiento batch**

Componente encargado de analizar históricos de eventos y producir métricas agregadas, indicadores de desempeño, patrones de comportamiento y reportes analíticos.

>**7. Módulo de consulta y monitoreo**

Componente orientado a exponer la información relevante del sistema para consulta, seguimiento y supervisión, como estado actual de una maleta, historial de recorrido y alertas registradas.


ID | Contenedor | Propósito principal
-- | -- | --
CTN-01 | Módulo de captura de eventos | Generar o recibir eventos del flujo de equipajes
CTN-02 | Broker de mensajería | Transportar eventos entre productores y consumidores
CTN-03 | Módulo de procesamiento en tiempo real | Procesar eventos en streaming y actualizar estados
CTN-04 | Módulo de detección de riesgo y alertas | Evaluar reglas y generar alertas de seguridad o anomalías
CTN-05 | Módulo de persistencia | Almacenar estados, eventos y alertas
CTN-06 | Módulo de procesamiento batch | Analizar históricos y generar métricas
CTN-07 | Módulo de consulta y monitoreo | Permitir la consulta del estado e histórico de las maletas

---
## Responsabilidades de cada contenedor

Cada contenedor del sistema cumple una responsabilidad específica dentro de la arquitectura orientada por eventos. La separación de responsabilidades permite reducir el acoplamiento, facilitar la escalabilidad y definir con claridad el papel de cada componente en el procesamiento de eventos operacionales, de seguridad y analíticos.
Este enfoque es coherente con la arquitectura distribuida y con el uso de productores, consumidores, streaming y batch exigidos por el proyecto.


ID | Contenedor | Responsabilidades principales | Entradas | Salidas | Interacción principal
-- | -- | -- | -- | -- | --
CTN-01 | Módulo de captura de eventos | Registrar y generar los eventos iniciales del sistema; normalizar la información proveniente de check-in, rastreo o inspección; publicar eventos en los tópicos correspondientes. | Datos de check-in, actualizaciones de ubicación, resultados de inspección, entradas simuladas | Eventos operacionales, de trazabilidad o seguridad | Broker de mensajería
CTN-02 | Broker de mensajería | Recibir, organizar y distribuir los eventos publicados por los productores; desacoplar emisores y consumidores; soportar el flujo asíncrono de mensajes. | Eventos generados por productores | Eventos disponibles en tópicos | Todos los módulos productores y consumidores
CTN-03 | Módulo de procesamiento en tiempo real | Consumir eventos desde los tópicos; actualizar el estado actual de la maleta; ejecutar transformaciones y análisis en streaming; detectar condiciones relevantes de forma inmediata. | Eventos de check-in, trazabilidad y seguridad | Estados actualizados, eventos analíticos intermedios, resultados de procesamiento | Broker de mensajería, persistencia, módulo de alertas
CTN-04 | Módulo de detección de riesgo y alertas | Evaluar reglas de riesgo y anomalías; identificar comportamientos sospechosos o no esperados; generar alertas para seguridad o monitoreo. | Eventos procesados, resultados de streaming, reglas del sistema | Eventos de riesgo detectado, anomalía detectada y alerta generada | Broker de mensajería, sistema de monitoreo, personal de seguridad
CTN-05 | Módulo de persistencia | Almacenar el estado actual de cada maleta, su historial de eventos, resultados de inspección y alertas; soportar consultas posteriores y alimentar el análisis batch. | Eventos procesados, alertas, estados actualizados | Registros persistidos, datos históricos, confirmaciones de almacenamiento | Módulo de consulta, módulo batch
CTN-06 | Módulo de procesamiento batch | Analizar históricos de eventos en lote; calcular métricas, indicadores y patrones agregados; generar información útil para evaluación del sistema y reportes. | Datos históricos almacenados | Métricas, reportes, indicadores, resultados agregados | Persistencia, módulo de monitoreo
CTN-07 | Módulo de consulta y monitoreo | Permitir consultar el estado actual e histórico de las maletas; visualizar alertas, incidencias y métricas; servir de apoyo a la supervisión operativa del MVP. | Solicitudes de consulta, datos históricos, alertas, estados actuales | Respuestas de consulta, vistas de monitoreo, resultados para supervisión | Persistencia, batch, personal operativo o administrador

---
## Flujo general del sistema

**1. Registro inicial de la maleta**
El flujo inicia cuando una maleta es registrada en el proceso de check-in. En este momento se asocia a un pasajero, un vuelo y un identificador único de rastreo.

**2. Generación y publicación de eventos**
A medida que la maleta avanza por el aeropuerto, el sistema de captura genera eventos asociados a su estado y ubicación, tales como registro, ingreso a banda, paso por puntos de control, envío a inspección o carga al vuelo. Estos eventos son publicados en los tópicos correspondientes del broker de mensajería.

**3. Distribución de eventos mediante el broker**
El broker de mensajería recibe los eventos generados por los productores y los distribuye a los consumidores interesados, permitiendo un flujo asíncrono y desacoplado entre componentes.

**4. Procesamiento en tiempo real**
El módulo de procesamiento en tiempo real consume los eventos desde los tópicos definidos y ejecuta análisis en streaming para actualizar el estado actual de cada maleta, consolidar su trazabilidad y extraer información relevante para la detección de anomalías o riesgos.

**5. Evaluación de riesgo y anomalías**
Con base en los eventos procesados, el módulo de detección de riesgo y alertas evalúa reglas previamente definidas para identificar comportamientos sospechosos, como permanencia excesiva en una zona, cambios de ruta inesperados o resultados de inspección con nivel de riesgo elevado.

**6. Generación de alertas**
Cuando se detecta una condición anómala o una situación de riesgo, el sistema genera un evento de alerta que puede ser consumido por el personal de seguridad, el sistema de monitoreo o los mecanismos de supervisión del MVP.

**7. Persistencia de información**
Tanto los eventos originales como los estados actualizados, resultados de análisis y alertas generadas son almacenados en el módulo de persistencia, con el fin de soportar trazabilidad histórica, consultas posteriores y procesamiento batch.

**8. Procesamiento batch sobre históricos**
A partir de la información almacenada, el módulo de procesamiento batch ejecuta análisis históricos y genera métricas agregadas, indicadores de desempeño, patrones de comportamiento y reportes analíticos. 

**9. Consulta y monitoreo**
Finalmente, el módulo de consulta y monitoreo permite acceder al estado actual de una maleta, su historial de recorrido, las alertas registradas y los resultados agregados producidos por el análisis batch.

Podríamos resumirlos en la siguiente tabla:


Orden | Etapa | Descripción
-- | -- | --
1 | Captura | Se registra la maleta y se generan eventos iniciales
2 | Publicación | Los eventos se publican en los tópicos de mensajería
3 | Distribución | El broker entrega los eventos a los consumidores correspondientes
4 | Procesamiento online | El sistema analiza eventos en tiempo real
5 | Detección | Se evalúan reglas de riesgo y anomalías
6 | Alerta | Se generan notificaciones o eventos críticos
7 | Persistencia | Se almacenan eventos, estados y alertas
8 | Procesamiento batch | Se analizan históricos y se calculan métricas
9 | Consulta | Se expone la información para monitoreo y seguimiento

