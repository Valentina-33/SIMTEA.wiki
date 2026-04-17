El sistema implementa un enfoque de procesamiento híbrido, combinando procesamiento en tiempo real (online) y procesamiento por lotes (batch). Esta combinación permite responder de manera inmediata a eventos críticos, al tiempo que se realiza un análisis histórico profundo sobre los datos generados.

<br>

> **Procesamiento online**

El procesamiento online se encarga de analizar los eventos a medida que son generados, permitiendo reaccionar en tiempo real ante cambios en el estado de las maletas o situaciones de riesgo.

Este procesamiento se realiza consumiendo eventos desde los tópicos del sistema, aplicando transformaciones y reglas de negocio para actualizar estados, detectar anomalías y generar alertas inmediatas.

Entre sus principales funciones se encuentran:

1. Actualizar el estado actual de la maleta
2. Registrar la ubicación en tiempo real
3. Detectar anomalías en el flujo (retrasos, rutas no esperadas)
4. Evaluar condiciones de riesgo
5. Generar alertas de seguridad

<br>

> **Procesamiento batch**

El procesamiento batch se encarga de analizar la información almacenada en el sistema a partir de históricos de eventos, permitiendo obtener métricas agregadas, patrones de comportamiento y resultados analíticos que no requieren respuesta inmediata.

Este tipo de procesamiento se ejecuta de forma periódica sobre los datos persistidos, facilitando el análisis global del sistema y la generación de información estratégica.

Entre sus principales funciones se encuentran:

1. Cálculo de tiempos promedio de tránsito de maletas
2. Identificación de zonas con mayor número de incidencias
3. Análisis de patrones de riesgo
4. Generación de reportes y métricas agregadas
5. Evaluación del desempeño del sistema