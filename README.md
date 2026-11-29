# Apuntes de Clase: Sistemas Digitales

Repositorio con mis apuntes, prácticas y conceptos clave de la materia **Sistemas Digitales**, explicados de forma clara y aterrizada a la práctica.

---

## Estructura General

* **Unidad 1 — Fundamentos y Control por Hardware:** Arquitectura de microcontroladores, manejo de bits y registros, lógica no bloqueante, *timers* por hardware e interrupciones externas (ISR).
* **Unidad 2 — Señales Analógicas, DSP y Visualización:** Conversión analógica-digital (ADC), muestreo de Nyquist, filtros digitales, FFT y control de pantallas LCD (paralelo e I2C).

---

## Unidad 1: Fundamentos y Control por Hardware

* **Microcontroladores y Memorias:** Diferencia frente a un microprocesador y funciones de **Flash** (código), **SRAM** (variables en ejecución) y **EEPROM** (datos persistentes).
* **Registros y Pines:** Uso de máscaras y operadores de bits para manipular hardware, registros atómicos en ESP32 y precaución con los pines de *strapping* al arrancar.
* **Tiempos e Interrupciones:** Reemplazar `delay()` con `millis()` para no bloquear el flujo, filtrar rebotes de pulsadores y usar *timers* con *prescaler* o interrupciones rápidas (`IRAM_ATTR`, variables `volatile` y patrón de bandera).

---

## Unidad 2: Señales Analógicas, DSP y Visualización

* **ADC en ESP32:** Paso de señal analógica a digital mediante muestreo, cuantificación y codificación (12 bits), cuidando el rango de voltaje/atenuación y priorizando **ADC1** frente a **ADC2** cuando se usa Wi-Fi.
* **Procesamiento Digital de Señales (DSP):** Cumplir el criterio de Nyquist ($f_s > 2 f_{\max}$) para evitar *aliasing*, limpiar ruido con filtros (como promedio móvil o FIR/IIR) y analizar frecuencias con la **FFT**.
* **Pantallas LCD (16x2):** Uso de memorias internas (**DDRAM**, **CGROM**, **CGRAM**), comparación entre conexión paralela y módulo **I2C** (reduciendo pines y ajustando contraste), y diagnóstico rápido de fallos comunes.

---

## Herramientas y Entornos

* **Lenguajes:** C / C++
* **Hardware:** Arduino Uno y ESP32 (sensores como LM35 y LCD 16x2)
* **Entornos:** Arduino IDE, ESP-IDF y Wokwi

---

## Autoría

* **Materia:** Sistemas Digitales
* **Autora:** Rosillo G. Odalis C.
