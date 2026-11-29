# Unidad 2 - Clase 1: Procesamiento Digital de Señales (DSP) y Pantallas LCD en ESP32

**Fecha:** 24/11/2026  

---

## 1. Procesamiento Digital de Señales (DSP)

El **Procesamiento Digital de Señales (DSP)** consiste en tomar una señal analógica del mundo real, convertirla a formato digital mediante un **ADC** (Conversor Analógico-Digital) y procesarla mediante algoritmos en un microcontrolador para limpiar el ruido, tomar decisiones y obtener datos más precisos.

### Señal Analógica vs. Señal Digital
* **Señal Analógica:** Puede tomar cualquier valor continuo en cualquier instante de tiempo (ej. la temperatura ambiente, el voltaje de un sensor).
* **Señal Digital:** Toma valores discretos (específicos) en intervalos de tiempo separados. Aunque existe una mínima pérdida de información al discretizar, permite manipular los datos en dispositivos electrónicos.

### Ventajas del DSP frente al procesamiento analógico
* **Inmunidad al ruido:** Menor susceptibilidad a interferencias electromagnéticas una vez digitalizada la señal.
* **Flexibilidad:** Los filtros se actualizan o modifican simplemente cambiando el código, sin rehacer circuitos físicos.
* **Precisión estable:** No sufre degradación ni cambios por envejecimiento de componentes físicos (como resistencias o capacitores).

---

## 2. Conversión Analógica-Digital (ADC)

El proceso de digitalización consta de tres etapas fundamentales:

```mermaid
flowchart LR
    A[Señal Analógica<br/>Continua] --> B[1. Muestreo<br/>Discretización en tiempo]
    B --> C[2. Cuantificación<br/>Discretización en amplitud]
    C --> D[3. Codificación<br/>Palabra binaria]
    D --> E[Señal Digital<br/>ESP32]
```

1. **Muestreo:** Captura de muestras de la señal a intervalos fijos de tiempo ($x[n]$).
   * **Periodo de muestreo ($T_s$):** Tiempo transcurrido entre dos muestras consecutivas (en segundos).
   * **Frecuencia de muestreo ($f_s$):** Cantidad de muestras tomadas por segundo ($f_s = \frac{1}{T_s}$).
2. **Cuantificación:** Redondeo del voltaje medido al escalón o nivel discreto más cercano (discretización en amplitud).
3. **Codificación:** Asignación de un número binario (palabra binaria) a cada nivel cuantificado.

### Resolución y Bits en el ESP32
La fórmula $2^n$ (donde $n$ es el número de bits) determina la **cantidad de niveles o valores digitales** en los que se puede dividir la señal:
* **1 bit:** $2^1 = 2$ valores
* **3 bits:** $2^3 = 8$ valores
* **10 bits:** $2^{10} = 1024$ valores
* **12 bits:** $2^{12} = 4096$ valores *(Resolución nativa del ADC del ESP32, trabajando internamente con buses de datos de 32 bits)*.

### Conceptos Clave del ADC
* **LSB (Bit Menos Significativo):** Representa el tamaño de cada "escalón" de voltaje; es decir, el voltaje mínimo que puede detectar el ADC:
  $$\text{LSB} = \frac{\text{Voltaje de Fondo de Escala}}{2^n}$$
* **Fórmula de conversión de lectura a Voltaje (ESP32 a 12 bits y 3.3 V):**
  $$V = \frac{\text{Valor ADC} \times 3.3}{4095}$$
  *(Se divide entre 4095 porque el conteo inicia en $0$ y llega hasta $4095$, sumando 4096 niveles).*
* **Método de conversión (SAR):** El ESP32 utiliza un ADC de *Aproximaciones Sucesivas* (búsqueda binaria iterativa bit a bit) para hallar el valor digital más cercano al voltaje de entrada. *(Nota: Tener más decimales en el cálculo por software no significa que el sensor sea más exacto).*

### Características del ADC en el ESP32
* **Atenuación:** Se puede configurar desde $0\text{ dB}$ hasta $11\text{ dB}$ para ampliar el rango de lectura de voltaje. **Regla:** Se debe elegir la atenuación más baja que logre cubrir el voltaje máximo entregado por el sensor para no perder resolución.
* **Decibelios (dB):** Unidad logarítmica que expresa la relación entre dos magnitudes (como potencia o voltaje) dentro de una escala.
* **Canales ADC del ESP32:**
  * **ADC1 (GPIO 32 al 39):** Recomendado para lecturas analógicas estables.
  * **ADC2:** Se bloquea y no puede utilizarse normalmente mientras el módulo **Wi-Fi** está activo.

---

## 3. Teorema de Muestreo de Nyquist y Aliasing

Para reconstruir correctamente una señal sin perder información, se debe cumplir la **condición de Nyquist**:

$$f_s > 2 \cdot f_{\max}$$

La frecuencia de muestreo ($f_s$) debe ser estrictamente **mayor al doble de la frecuencia máxima** ($f_{\max}$) presente en la señal de entrada (es decir, se necesitan como mínimo más de dos muestras por cada ciclo de la señal).

* **Aliasing:** Efecto de distorsión que ocurre cuando no se cumple el criterio de Nyquist ($f_s \le 2 \cdot f_{\max}$), provocando que el sistema interprete frecuencias altas como si fueran frecuencias bajas falsas. Para evitarlo, se coloca un **filtro pasa-bajas (antialiasing)** antes de la entrada del ADC.

---

## 4. Operaciones y Filtros Digitales

* **Convolución discreta:** Operación matemática que multiplica las muestras de entrada por los coeficientes de un filtro para obtener una señal filtrada.
* **Filtrado digital (FIR / IIR):** Algoritmos utilizados para eliminar ruido o bandas de frecuencia no deseadas (filtros pasa-bajas, pasa-altas, etc.).
* **Filtro de Promedio Móvil:** Suaviza la señal promediando las últimas $N$ muestras.
  * *Ventaja:* Muy fácil de programar y reduce eficazmente picos de ruido por interferencias.
  * *Desventaja:* Introduce un ligero retardo (latencia) en la respuesta de la señal.
* **FFT (Transformada Rápida de Fourier):** Algoritmo que transforma una señal del dominio del tiempo al dominio de la frecuencia.
  * *Utilidad:* Permite detectar interferencias y medir la **frecuencia dominante** de una señal. Al trabajar con señales reales, el espectro es simétrico, por lo que se analiza la mitad útil (hasta la frecuencia de Nyquist, $f_s/2$).

---

## 5. Caso Práctico: Sensor de Temperatura LM35

```mermaid
flowchart LR
    S[Sensor LM35<br/>10 mV/°C] --> F[Filtro RC<br/>Capacitor cerámico]
    F --> A[ESP32 - ADC1<br/>12 bits]
    A --> C[Código DSP<br/>Conversión y Filtro]
    C --> L[Pantalla LCD<br/>16x2]
```

1. **Adquisición:** El sensor **LM35** convierte la temperatura en grados Celsius ($^\circ\text{C}$) a una señal analógica en milivoltios ($10\text{ mV}/^\circ\text{C}$).
2. **Acondicionamiento:** Se puede aplicar un filtro físico pasa-bajas (usando una resistencia y un **capacitor cerámico**, conocido coloquialmente como *"de lenteja"*) o un filtro digital en código.
3. **Procesamiento y Salida:** El ADC convierte el voltaje a un número digital, el código calcula la temperatura, toma decisiones de control y muestra el resultado en la pantalla LCD.

---

## 6. Pantallas LCD (16x2) en ESP32

Una pantalla **LCD** (*Liquid Crystal Display* o Pantalla de Cristal Líquido) funciona bloqueando o dejando pasar la luz de fondo (*retroiluminación*) para formar caracteres en una matriz (comúnmente de **16 columnas x 2 filas**).

### Memorias internas del controlador LCD
* **DDRAM:** Almacena los caracteres que se están mostrando actualmente en pantalla.
* **CGROM:** Contiene el mapa de caracteres estándar pregrabados de fábrica.
* **CGRAM:** Memoria editable donde el usuario puede dibujar símbolos personalizados (ej. símbolo de grados `°`, flechas, íconos).

### Conexión Paralela vs. Módulo Adaptador I2C (PCF8574)

| Característica | Conexión Paralela (Directa) | Módulo Adaptador I2C (`PCF8574`) |
| :--- | :--- | :--- |
| **Pines requeridos en ESP32** | Muchos (6 a 11 pines: modo 4 u 8 bits) | Solo **2 pines** de datos (`SDA` y `SCL`) + alimentación |
| **Velocidad de escritura** | Escritura directa más rápida | Escritura serial (suficiente para texto) |
| **Componentes extra** | Requiere potenciómetro externo para contraste | Incluye **trimmer** de contraste, **jumper** para luz de fondo y selector de dirección I2C |

### Solución de Problemas Comunes (Troubleshooting)

* **Aparecen cuadros negros en la fila superior:** Voltaje excesivo en el pin de contraste (`V0`). *Solución:* Ajustar el **trimmer** de contraste.
* **Pantalla encendida pero en blanco (sin letras):** Voltaje de contraste muy bajo o falta de inicialización. *Solución:* Revisar el trimmer y verificar las conexiones hacia el ESP32.
* **Caracteres raros o corruptos:** Fallo en la comunicación de datos. *Solución:* Revisar el cableado de los pines `SDA` y `SCL` o el código de dirección I2C.
* **Lecturas analógicas que saltan erráticamente:** Interferencia con el Wi-Fi o ruido. *Solución:* Asegurarse de conectar el sensor al **ADC1** (pines GPIO 32 al 39) y aplicar un filtro de promedio móvil.

---

## Declaración de Uso de Inteligencia Artificial

> **Nota de transparencia:** Este documento fue estructurado, corregido ortográficamente y verificado conceptualmente con el apoyo de un modelo de Inteligencia Artificial (Gemini) a partir de apuntes manuscritos/digitales tomados en clase. La IA se utilizó exclusivamente para mejorar la redacción técnica, validar fórmulas matemáticas y generar diagramas explicativos en formato Mermaid para facilitar su estudio y publicación en GitHub.