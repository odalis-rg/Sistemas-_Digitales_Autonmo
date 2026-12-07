# Unidad 2 - Clase 2: Sistemas Operativos de Tiempo Real (RTOS) y Protocolos de Comunicación

**Fecha:** 01/02/2026

## 1. Introducción a RTOS (Real-Time Operating System)

Un **RTOS (Sistema Operativo de Tiempo Real)** permite dividir un programa complejo en varias tareas independientes (*tasks*), donde cada parte funciona como un "mini programa" que se ejecuta de manera concurrente y organizada.

### Componentes clave de un RTOS

* **Tareas (*Tasks*):** Fragmentos independientes de código con una función específica.
* **Prioridades:** Nivel de urgencia asignado a cada tarea para decidir cuál debe ejecutarse primero.
* **Planificador (*Scheduler*):** Es el "director de orquesta" del sistema; gestiona el tiempo del procesador y decide qué tarea entra en ejecución según su prioridad y estado.

### ¿Por qué usar RTOS frente al *Super Loop*?

En la programación tradicional (*Super Loop* o bucle infinito `loop()`), las instrucciones se ejecutan una detrás de otra. Si una tarea tarda mucho (por ejemplo, leer un sensor lento o esperar una conexión), bloquea a todas las demás. El **RTOS resuelve este problema** permitiendo que tareas críticas interrumpan a las menos urgentes sin perder el control del tiempo.

### Sistema Operativo General (SOG) vs. RTOS

| Característica | Sistema Operativo General (Windows, Linux) | RTOS (ej. FreeRTOS en ESP32) |
| :--- | :--- | :--- |
| **Objetivo principal** | Maximizar el rendimiento general y la experiencia del usuario (multitarea fluida). | **Determinismo:** Garantizar que las tareas críticas se ejecuten dentro de un tiempo exacto. |
| **Gestión de ejecución** | Reparte el tiempo de CPU de forma equitativa entre programas; los tiempos de respuesta pueden variar. | Trabaja estrictamente por **prioridades**: si llega una tarea de alta prioridad, **paraliza (preempts)** a las de menor prioridad de inmediato. |
| **Consumo de recursos** | Alto (requiere gigabytes de RAM y procesadores potentes). | Muy ligero (corre en microcontroladores con pocos kilobytes de RAM). |

## 2. FreeRTOS en el ESP32

El ESP32 integra de forma nativa **FreeRTOS** y cuenta con dos núcleos de procesamiento (**Core 0** y **Core 1**). Al programar una tarea en FreeRTOS, podemos definir:

1. La función que ejecutará la tarea.
2. El tamaño de memoria asignado (*Stack*).
3. Su **nivel de prioridad** (a mayor número, mayor prioridad).
4. El **núcleo específico** en el que correrá (*Pinning to Core*).

```
flowchart TD
    S[Planificador / Scheduler] --> C0[Núcleo 0 - Core 0<br/>Ej. Wi-Fi y Bluetooth]
    S --> C1[Núcleo 1 - Core 1<br/>Ej. Lógica de Usuario]
    C1 --> T1[Tarea 1: Prioridad Alta<br/>Lectura de Emergencia]
    C1 --> T2[Tarea 2: Prioridad Media<br/>Control de Sensores]
    C1 --> T3[Tarea 3: Prioridad Baja<br/>Actualizar Pantalla LCD]
```

### ¿Qué pasa si dos tareas tienen la misma prioridad?

No se ejecutan exactamente al azar, sino que el planificador aplica una técnica llamada ***Round-Robin* con *Time Slicing*** (reparto por turnos): les asigna pequeños intervalos de tiempo iguales (llamados *ticks*, generalmente de $1\text{ ms}$) y va alternando entre ellas para que ambas avancen.

### Problemas en la Arquitectura RTOS y cómo se resuelven

Al tener múltiples tareas corriendo al mismo tiempo y compartiendo recursos (como una pantalla LCD, una variable global o un bus de comunicación), surgen dos problemas graves:

1. **Pérdida o corrupción de datos (*Race Conditions*):** Dos tareas intentan leer y modificar el mismo dato simultáneamente, dejando información incompleta o errónea.
2. **Saturación o colisión en la comunicación:** Dos tareas intentan enviar datos por el mismo cable/bus al mismo tiempo, mezclando las señales.

**La solución: El Mutex ("Una sola llave")**
Para evitar estos conflictos se utiliza un **Mutex** (*Mutual Exclusion*), que funciona literalmente como **una única llave de acceso** al recurso compartido (por ejemplo, el bus de comunicación):
* La tarea que necesita usar el bus pide la llave.
* Mientras la tenga, **ninguna otra tarea puede usar ese bus** (deben esperar en cola).
* Cuando termina de transmitir, devuelve la llave para que otra tarea pueda pasar.

## 3. Protocolos de Comunicación en Sistemas Embebidos

### A. Comunicación UART (Asíncrona)

El protocolo **UART** (*Universal Asynchronous Receiver-Transmitter*) establece una comunicación **punto a punto** (conecta directamente un dispositivo emisor con un receptor) sin compartir una línea de reloj.

* **Sincronización:** Al no tener cable de reloj, ambos dispositivos deben configurarse previamente a la **misma velocidad de transmisión** (*Baud Rate*, por ejemplo, $9600$ o $115200\text{ bps}$).
* **Estructura de la trama:** Como la comunicación es asíncrona, cada paquete de datos necesita delimitarse mediante:
  * **Bit de inicio (*Start bit*):** Indica al receptor que va a comenzar a llegar un dato.
  * **Bits de datos:** La información útil (generalmente 8 bits / 1 byte).
  * **Bit(s) de parada (*Stop bit*):** Marca el final de la trama de datos.

```
sequenceDiagram
    participant TX as Transmisor (TX)
    participant RX as Receptor (RX)
    Note over TX,RX: Misma velocidad (Baud Rate) configurada en ambos
    TX->>RX: Bit de Inicio (Start) + Byte de Datos + Bit de Parada (Stop)
```

### B. Ventajas del Protocolo I2C (Síncrono)

El protocolo **I2C** (*Inter-Integrated Circuit*) es un bus síncrono muy utilizado para conectar sensores y pantallas (como el LCD 16x2):

* **Pocos cables:** Solo requiere **2 líneas** (`SDA` para datos y `SCL` para el reloj), sin importar cuántos dispositivos se conecten.
* **Conexión multidispositivo (Maestro-Esclavo):** Permite conectar múltiples sensores o actuadores al mismo par de cables, ya que cada dispositivo tiene una **dirección única** (ej. `0x27` para una pantalla LCD).
* **Confirmación de entrega (ACK/NACK):** El receptor envía una señal de confirmación tras recibir cada byte, asegurando que el mensaje llegó correctamente.

### C. Protocolo SPI (Síncrono de Alta Velocidad)

El protocolo **SPI** (*Serial Peripheral Interface*) es un protocolo de comunicación **síncrono** diseñado para el intercambio de datos a **altas velocidades** (mucho más rápido que UART e I2C, ideal para pantallas gráficas, memorias SD o sensores rápidos).

Utiliza **4 señales principales** para operar:

1. **MOSI** (*Master Out Slave In*): Línea por donde el maestro envía datos al esclavo.
2. **MISO** (*Master In Slave Out*): Línea por donde el esclavo responde datos al maestro.
3. **SCLK / SCK** (*Serial Clock*): Señal de reloj generada por el maestro para sincronizar los bits.
4. **SS / CS** (*Slave Select / Chip Select*): Pin que permite al maestro activar o seleccionar con qué dispositivo esclavo desea comunicarse en ese momento.

### Resumen Comparativo de Protocolos

| Protocolo | Tipo | Cables principales | Topología | Velocidad |
| :--- | :--- | :--- | :--- | :--- |
| **UART** | Asíncrono | 2 (`TX`, `RX`) | Punto a punto (1 a 1) | Baja / Media |
| **I2C** | Síncrono | 2 (`SDA`, `SCL`) | Multimaestro / Multiesclavo (por dirección) | Media |
| **SPI** | Síncrono | 4 (`MOSI`, `MISO`, `SCLK`, `CS`) | Maestro - Multiesclavo (por pin `CS`) | **Alta** |

## Declaración de Uso de Inteligencia Artificial

> **Nota de transparencia:** Este documento fue estructurado, corregido ortográficamente y completado conceptualmente con el apoyo de un modelo de Inteligencia Artificial (Gemini) a partir de apuntes tomados en clase. La IA se utilizó para desarrollar los puntos que quedaron pendientes en las notas originales (como la comparación con sistemas operativos generales, el funcionamiento técnico del *Mutex* y las ventajas del bus I2C), validar la terminología técnica de protocolos de comunicación y generar diagramas explicativos en formato Mermaid para facilitar su estudio en GitHub.