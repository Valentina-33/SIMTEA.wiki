## **1. Alcance técnico real del MVP.**

El MVP del proyecto SIMTEA no buscará replicar la complejidad completa de un sistema aeroportuario real, sino implementar una versión funcional y demostrable de una plataforma distribuida de monitoreo y trazabilidad de equipajes.

En esta primera versión se incluirán las siguientes capacidades:

* Registro de maletas con identificador único
* Generación de eventos de trazabilidad y seguridad
* Publicación de eventos en tópicos de mensajería
* Procesamiento en tiempo real de eventos relevantes
* Detección básica de anomalías y condiciones de riesgo
* Persistencia del estado actual e historial de eventos
* Consulta del estado e historial de una maleta
* Procesamiento batch sobre históricos para métricas simples

**2. Tecnologías seleccionadas.**
Componente | Tecnología sugerida | Justificación
-- | -- | --
Lenguaje principal | Scala | Está alineado con programación funcional y con Spark
Broker de mensajería | Apache Kafka | Ideal para arquitectura orientada por eventos y tópicos
Procesamiento online | Spark Structured Streaming | Permite consumir y procesar eventos en tiempo real
Procesamiento batch | Apache Spark | Reutiliza el mismo ecosistema para análisis histórico
Persistencia operativa | PostgreSQL | Fácil de usar, estable y suficiente para el MVP
Serialización de eventos | JSON | Simple, legible y fácil de depurar
Contenedorización | Docker | Facilita despliegue y pruebas locales
Documentación y diagramas | Markdown + Mermaid | Integrable con Wiki y fácil de mantener


**3. Estructura general por módulos.**
```
simtea/
│
├── docs/
├── diagrams/
├── docker/
├── data/
│
├── event-producer/
├── streaming-processor/
├── alert-service/
├── persistence-service/
├── batch-processor/
├── monitoring-api/
│
└── docker-compose.yml
```

> event-producer/

Simula o genera eventos del sistema:

* maleta registrada
* ubicación actualizada
* escaneo completado
* maleta cargada
* etc.

Este módulo sirve para alimentar Kafka.

> streaming-processor/

Consume eventos desde Kafka y hace:

* normalización
* actualización de estado
* detección inicial de anomalías
* evaluación de riesgo simple
* publicación de resultados

Aquí va el corazón de Spark Streaming.

> alert-service/

Recibe eventos de riesgo o anomalía y:

* genera alerta estructurada
* la publica o la guarda
* la deja disponible para monitoreo

> persistence-service/

Se encarga de persistir:

* estado actual de maletas
* historial de eventos
* alertas

Aquí pueden tener una API o consumidor simple.

> batch-processor/

Lee históricos y calcula:

* tiempos promedio
* cantidad de alertas
* zonas con más incidencias
* métricas por periodo

> monitoring-api/

Expone consultas para el MVP:

* consultar maleta por ID
* consultar historial
* consultar alertas
* consultar métricas batch
