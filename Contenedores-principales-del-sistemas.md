**1. Módulo de captura de eventos**

Componente encargado de generar o recibir los eventos iniciales asociados al flujo de las maletas, como registro, etiquetado, cambios de ubicación, ingreso a inspección y actualizaciones operativas.

**2. Broker de mensajería**

Infraestructura encargada de gestionar los tópicos del sistema y transportar los eventos entre productores y consumidores. Este componente constituye el núcleo de la arquitectura orientada por eventos.

**3. Módulo de procesamiento en tiempo real**

Componente responsable de consumir eventos desde los tópicos y ejecutar análisis en streaming para actualizar estados, identificar anomalías y procesar reglas de seguridad en tiempo real.

**4. Módulo de detección de riesgo y alertas**

Componente encargado de evaluar condiciones de riesgo o comportamientos anómalos, y generar alertas cuando se detectan situaciones que requieren atención de seguridad o monitoreo especial.

**5. Módulo de persistencia**

Componente responsable de almacenar el estado actual de las maletas, el historial de eventos, las alertas generadas y la información necesaria para consultas posteriores o procesamiento batch.

**6. Módulo de procesamiento batch**

Componente encargado de analizar históricos de eventos y producir métricas agregadas, indicadores de desempeño, patrones de comportamiento y reportes analíticos.

**7. Módulo de consulta y monitoreo**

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
