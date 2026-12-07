# Unidad 2 - Clase 3: Protocolos de Comunicación en ESP32 (UART, I2C y SPI)

**Fecha:** 12/02/2026

## 1. Comunicación UART en el ESP32

El protocolo **UART** (*Universal Asynchronous Receiver-Transmitter*) es una comunicación **asíncrona** y **Full-Duplex** (permite enviar y recibir datos simultáneamente por líneas separadas).

### Reglas de Conexión Física

1. **Conexión cruzada:** El pin transmisor (`TX`) de un dispositivo debe conectarse al pin receptor (`RX`) del otro, y viceversa.

2. **Referencia común:** Ambos dispositivos deben compartir exactamente la misma tierra (`GND`) para que los niveles lógicos de voltaje se interpreten correctamente.

```
flowchart LR
    subgraph D1 [Dispositivo 1]
        TX1[TX]
        RX1[RX]
        GND1[GND]
    end
    subgraph D2 [Dispositivo 2]
        RX2[RX]
        TX2[TX]
        GND2[GND]
    end
    TX1 ---> RX2
    RX1 <--- TX2
    GND1 --- GND2

```

### Puertos UART del ESP32

El ESP32 cuenta con **3 controladores UART por hardware**:

* **UART 0 (`GPIO 1` TX / `GPIO 3` RX):** Utilizado por defecto para cargar el programa (*flasheo*) y mostrar mensajes en el Monitor Serie al iniciar.

* **UART 1:** Reservado internamente en muchos módulos (conectado a la memoria Flash SPI), aunque sus pines pueden reasignarse.

* **UART 2 (`GPIO 16` RX / `GPIO 17` TX):** Disponible y cómodo para conectar módulos externos en prácticas (GPS, Bluetooth, otro microcontrolador, etc.).

### Diferencia entre USB y UART

El puerto **USB de una computadora no es igual a UART**; utilizan estándares eléctricos y protocolos distintos. Para que la PC se comunique con el ESP32, se requiere un **chip conversor USB-a-UART** (como el `CP2102` o `CH340`) integrado en la placa de desarrollo:

```
flowchart LR
    PC[Computadora] <-->|Protocolo USB| CHIP[Chip Conversor<br/>USB - UART]
    CHIP <-->|Señales UART TX/RX| ESP[ESP32]

```

## 2. Protocolo I2C (Inter-Integrated Circuit)

El protocolo **I2C** es un bus de comunicación **síncrono** donde el maestro marca el ritmo de trabajo mediante una señal de reloj.

### Arquitectura y Bus Compartido

Utiliza únicamente dos líneas principales compartidas entre todos los dispositivos conectados en paralelo:

* **`SDA` (*Serial Data*):** Línea bidireccional por donde viajan los datos.

* **`SCL` (*Serial Clock*):** Línea por donde el Maestro envía los pulsos de reloj.

* **Direccionamiento:** Cada dispositivo esclavo se identifica mediante una **dirección única** (etiqueta hexadecimal, por ejemplo: `0x27` o `0x3F` para pantallas LCD, `0x68` para relojes RTC).

```
flowchart TD
    ESP[ESP32 - Maestro] --- BUS_SDA[Línea SDA - Datos]
    ESP --- BUS_SCL[Línea SCL - Reloj]
    BUS_SDA --- LCD[Pantalla LCD<br/>Dir: 0x27]
    BUS_SCL --- LCD
    BUS_SDA --- SEN[Sensor<br/>Dir: 0x48]
    BUS_SCL --- SEN
    BUS_SDA --- RTC[Reloj RTC<br/>Dir: 0x68]
    BUS_SCL --- RTC

```

### Funcionamiento Eléctrico: Drenaje Abierto y Resistencias Pull-Up

* Los pines I2C operan en configuración de **drenaje abierto (*Open-Drain*)**: los dispositivos solo pueden llevar la línea a nivel bajo (`0` / `GND`), pero no pueden empujarla a nivel alto por sí solos.

* Por ello, el bus requiere **resistencias *Pull-Up*** conectadas a $V_{CC}$ ($3.3\text{ V}$ en el ESP32), las cuales devuelven las líneas `SDA` y `SCL` a su estado normal de reposo (nivel alto `1`) cuando nadie está transmitiendo.

### Trama y Reglas de Sincronización en I2C

```
flowchart LR
    S[Start] --> DIR[Dirección 7 bits<br/>+ 1 bit R/W]
    DIR --> ACK1[ACK / NACK]
    ACK1 --> DAT[Dato 8 bits<br/>MSB primero]
    DAT --> ACK2[ACK / NACK]
    ACK2 --> P[Stop]

```

1. **Condiciones `Start` y `Stop`:** Ocurren como excepciones cuando `SDA` cambia mientras `SCL` se mantiene en nivel alto (`1`).

2. **Dirección + Bit de Lectura/Escritura (`R/W`):** El maestro envía 7 bits con la dirección del esclavo con el que desea hablar, seguidos de 1 bit que indica la operación:

   * `0` $\rightarrow$ **Escribir** (*Write*) en el esclavo.

   * `1` $\rightarrow$ **Leer** (*Read*) desde el esclavo.

3. **Confirmación (`ACK` vs. `NACK`):**

   * **`ACK` (*Acknowledge*):** El esclavo baja la línea `SDA` para confirmar que recibió el mensaje y está presente.

   * **`NACK` (*Not Acknowledge*):** La línea queda en alto; ocurre cuando un esclavo no responde (por ejemplo, si la dirección no existe o está desconectado).

4. **Transmisión de datos (8 bits):** Se envían en paquetes de 1 byte, comenzando por el **bit más significativo (MSB)**.

5. **Regla de estabilidad de datos:** Durante la transmisión normal, `SDA` **cambia** de valor únicamente cuando `SCL` está en **bajo**, y el receptor **lee** el bit cuando `SCL` está en **alto**.

## 3. Protocolo SPI (Serial Peripheral Interface)

El protocolo **SPI** es un bus **síncrono de alta velocidad** diseñado para intercambiar grandes volúmenes de datos de forma rápida y directa (por ejemplo, entre el procesador maestro y una memoria Flash, tarjeta SD o pantalla gráfica).

### Pines Principales en el ESP32 (Bus VSPI por defecto)

* **`SCK` / `SCLK` (`GPIO 18`):** Reloj generado por el Maestro para sincronizar el ritmo de envío.

* **`MOSI` (`GPIO 23`):** *Master Out Slave In* — Datos que salen del Maestro hacia el Esclavo.

* **`MISO` (`GPIO 19`):** *Master In Slave Out* — Datos que vuelven del Esclavo hacia el Maestro.

* **`CS` / `SS` (`GPIO 5`):** *Chip Select* / *Slave Select* — Pin de selección directa (se activa generalmente en nivel bajo `0` para elegir con qué esclavo comunicarse).

### Características Clave de SPI

* **Alta velocidad, mayor cableado:** Es mucho más rápido que I2C y UART, pero requiere más pines (un pin `CS` adicional por cada dispositivo esclavo nuevo).

* **Comunicación simultánea (Full-Duplex):** Mientras el maestro envía bits por `MOSI`, el esclavo responde al mismo ritmo por `MISO`.

* **Bytes de relleno (*Dummy Bytes*):** Si el maestro solo desea **leer** datos de un esclavo, igualmente debe generar pulsos de reloj enviando bytes de relleno (como `0x00` o `0xFF`) por `MOSI` para impulsar la respuesta del esclavo.

* **Orden de bits:** Generalmente se envía primero el **bit más significativo (MSB)**, aunque es configurable.

* **4 Modos de Operación SPI:** Se configuran combinando dos parámetros de reloj:

  * **`CPOL` (*Clock Polarity*):** Define el nivel lógico del reloj cuando está en reposo (`0` = bajo, `1` = alto).

  * **`CPHA` (*Clock Phase*):** Define en qué flanco del reloj (subida o bajada) se captura o lee cada bit.

## 4. Cuadro Comparativo Final: ¿Cuál elegir?

| Protocolo | Uso Principal / Caso Ideal | Ventaja Clave | 
| ----- | ----- | ----- | 
| **UART** | Comunicación directa entre **dos equipos** que conversan entre sí (PC-ESP32, módulos GPS/GSM). | No requiere señal de reloj; estándar universal punto a punto. | 
| **I2C** | Conectar múltiples **dispositivos o sensores lentos** (LCD, temperatura, relojes RTC). | Utiliza **pocos pines** (solo 2 cables `SDA` y `SCL`) para muchos dispositivos. | 
| **SPI** | Aplicaciones que exigen **alta velocidad** (memorias Flash, tarjetas SD, pantallas TFT). | Transferencia de datos muy rápida y simultánea (Full-Duplex). | 

## Declaración de Uso de Inteligencia Artificial

> **Nota de transparencia:** Este documento fue transcrito, corregido ortográficamente y estructurado en formato Markdown con el apoyo de un modelo de Inteligencia Artificial (Gemini) a partir de apuntes manuscritos tomados en clase. La IA se empleó para digitalizar el contenido de las fotografías, precisar detalles técnicos (como la polaridad de las resistencias *pull-up*, los pines por defecto en el ESP32 y la definición de `CPOL`/`CPHA`) y generar diagramas visuales en Mermaid para facilitar su estudio y publicación en GitHub.