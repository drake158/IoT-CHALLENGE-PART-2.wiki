# Estructura de la documentación
---
# Resumen
Durante esta etapa del challenge, se retomará el dispositivo IoT diseñado previamente y se le implementará la conectividad mediante un embedded server [1]. A través de este servidor, cualquier dispositivo conectado a la red local generada por la ESP-32 podrá acceder a un dashboard, el cual desplegará datos históricos recopilados por los sensores, información en tiempo real, notificaciones y una funcionalidad para desactivar las alarmas que se activen en el sitio de medición. A continuación se presentará el proceso de diseño previo y el desarrollo de las nuevas funcionalidades de conectividad.

---

# Justificación
La integración de un servidor embebido en el dispositivo se justifica por su capacidad de procesar datos localmente, reducir la dependencia de la conectividad externa y garantizar la continuidad del servicio en entornos críticos.

En primer lugar, el uso de un servidor embebido permite que los datos de los sensores escogidos durante la primera fase (acelerómetro, lluvia, humedad del suelo, vibración) se analicen directamente en el dispositivo, generando alertas inmediatas sin necesidad de depender de la nube. Este enfoque de “edge computing” reduce la latencia y hace que los sistemas de alerta sean más confiables, especialmente en zonas rurales con conectividad inestable [2].

Otra ventaja clave es la resiliencia ante fallos de red. Como evidencia el estudio "Landslide Monitoring and Early Warning System based on Edge Computing" la operación local del sistema con servidores intermedios permite mantener el registro de datos y la activación de alertas, incluso cuando la red móvil presenta interrupciones temporales [2].

Finalmente, estudios recientes resaltan que los sistemas IoT aplicados a deslizamientos no solo deben ser tecnológicamente eficientes, sino también autónomos y de bajo costo, para poder implementarse en comunidades vulnerables donde la infraestructura es limitada. El procesamiento local mediante servidores embebidos es, por tanto, una solución práctica que fortalece la efectividad de los sistemas de alerta temprana y aporta directamente a la reducción de riesgos de desastre [3].

---

# Solución Propuesta

## Críterios de diseño y estándares

### Estándares de ingeniería aplicados
Para el desarrollo del prototipo IoT de detección de deslizamientos se tuvieron en cuenta los siguientes estandares básicos de ingeniería:

- Seguridad electrica: se emplean dispositivos de bajo voltaje (3.3V y 5V), lo cual evita riesgos electricos para usuarios y operadores.  
- Proteccion ambiental: los sensores y componentes estarán protegidos en una caja plástica con nivel de sellado básico, lo que reduce afectaciones por lluvia y polvo.  
- Confiabilidad: se implementa la lectura de al menos tres variables diferentes (inclinación, lluvia y humedad/vibración), de modo que la alerta no dependa de una única variabale.  
- Compatibilidad de red: el sistema utiliza un servidor web embebido en el ESP32 que solo funciona dentro de la red de la Alcaldía, cumpliendo con la restricción planteada.  
- Usabilidad: el tablero de control es accesible desde cualquier navegador en un PC o celular conectado a la WLAN, sin necesidad de instalar software adicional.  

### Criterios de diseño establecidos
Los criterios de diseño definidos para el prototipo fueron los siguientes:

1. Numero de variables mínimas: el sistema debe integrar al menos tres señales independientes (inclinación, lluvia, humedad/vibración) para validar una alerta.

2. Lógica de fusión: la activación de las alarmas debe depender de las multiples variables medidas.

3. Notificaciones "in situ": se implentarán notificaciones en el lugar de medida, en este caso se utilizarían luces LED, un buzzer y una pantalla OLED con las variables medidas.

4. Red embebida: el tablero de control debe estár alojado en un servidor embebido en la ESP-32.

5. Acceso restringido: el tablero de control solo estará disponible para dispositivos conectados a la red Wi-Fi de la Alcaldía.

6. Visualización de información: el tablero debe mostrar valores actuales de cada variable y un histórico reciente en forma de lista o gráfica. 

7. Notificación doble: el sistema debe generar alerta local y alerta en el tablero de control. 

8. Desactivación de alarmas: por medio de el dashboard se debe poder desactivar las alarmas en sitio.

9. Ejecución en tiempo real: las lecturas de sensores deben realizarse desde una rutina de interrupción (ISR) o un hilo paralelo para no afectar la respuesta del sistema.

---

## Restricciones de diseño
Desde el punto de vista económico, se identificaron limitaciones relacionadas con la calidad de los sensores empleados. Aunque los componentes utilizados cumplen con los requisitos mínimos establecidos, la incorporación de sensores de mayor precisión permitiría mejorar la capacidad de detección, generar alertas más tempranas y disminuir la probabilidad de activaciones innecesarias del sistema de alarma.

Asimismo, el sistema presenta restricciones derivadas de las características propias de sus componentes. En primer lugar, los sensores disponibles ofrecen un rango de precisión limitado, lo que puede producir lecturas con cierto nivel de ruido o variabilidad en condiciones ambientales extremas. De manera complementaria, el microcontrolador utilizado dispone de recursos reducidos de procesamiento y memoria, lo que limita la implementación de algoritmos avanzados de análisis y filtrado de datos en tiempo real.

Otro aspecto a considerar es la autonomía energética del dispositivo, la cual depende directamente de la capacidad de la fuente de alimentación seleccionada. Esta condición puede afectar el tiempo de operación continua en zonas donde no exista acceso a redes eléctricas convencionales.

Adicionalmente, la conectividad del sistema presenta restricciones significativas. Por un lado, el servidor embebido instalado en el dispositivo depende de la estabilidad de la red local que este genere, lo que puede limitar el acceso simultáneo de múltiples usuarios y restringir la disponibilidad de los datos en entornos de alta demanda. Por otro lado, al conectarse a la WLAN proporcionada por la alcaldía, el sistema queda sujeto a las condiciones de cobertura, ancho de banda y políticas de seguridad impuestas por la administración de la red, factores que podrían afectar la continuidad del servicio, la velocidad de transmisión de datos y la confiabilidad de las notificaciones.

Finalmente, la integración de múltiples sensores en un solo sistema requiere una calibración periódica para asegurar la coherencia de los datos, lo que representa un desafío adicional en términos de mantenimiento.

---

## Diseño del sistema IoT
### Diseño preliminar del dispositivo IoT
Durante la fase previa del challenge se creó un dispositivo IoT con el objetivo de captar diferentes variables del ambiente como la humedad del suelo, la lluvia, la inclinación del suelo y las vibraciones mediante sensores como el Raindrop Detector [4], MPU6050 (acelerómetro) [5] , FC-28 (humedad del suelo) [6] y el SW-420 (vibración) [7]. En contraste con la fase anterior, ahora la medida de las variables se hacen en ISR (Interrupt service routine) para mejorar el rendimiento del programa y asegurando que las mediciones se tomen en tiempo real, es decir, cuando un pin detecte input toma la medida imediatamente a través de un ISR [10]. A partir de los datos captados mediante los sensores se implementó una lógica de fusión que compara y combina las variables para determinar el nivel de alerta que se va a emitir. Todas las alertas de esta primera fase eran "in situ", es decir, en el lugar de la medida. En este caso se implementaron alertas de color mediante luces LED (roja, amarilla y verde, dependiendo de el nivel de alerta) y un buzzer para complementar la alerta visual, además la representación visual de las variabes mediante una pantalla OLED. Posterior se determinó el uso de la ESP-32 en modo STA (station mode) [9], de esta manera la ESP-32 tiene la capacidad de acceder a la WLAN de la Alcaldía (simulada con el hotspot móvil) y así solo los usuarios conectados direactamente a la red de la Alcaldía pueden acceder al dashboard ya que este se aloja en un servidor embebido dentro de la ESP-32. 

### Diagrama de Bloques

<img width="663" height="1552" alt="Diagrama de bloques" src="https://github.com/user-attachments/assets/7039fd03-b654-48e4-86b1-7705a0436e5a" />

### UML propuesto

![Derrumbes UML](https://github.com/user-attachments/assets/658b76ed-9040-4d13-a5f1-21f76b849682)

### Esquemáticos de interconexión

<img width="1350" height="850" alt="Diagrama de conexion" src="https://github.com/user-attachments/assets/bcacb734-1f38-4bfe-955c-479742dafdf7" />

### Definición de umbrales
Se requirió definir valores de referencia o límites para cada variable medida. Estos umbrales permiten identificar cuándo un cambio en las condiciones del terreno o del clima representa un riesgo real y debe generar una alerta. Establecerlos de forma adecuada asegura que las alarmas no se activen por pequeñas variaciones normales del ambiente, pero sí respondan rápidamente cuando la pendiente, la lluvia o la humedad superen niveles que indiquen posible inestabilidad en el talud. A continuación se describen estos umbrales en una tabla.

#### Tabla de umbrales

| subsistema | constante / regla | valor | significado |
|---|---|---:|---|
| lluvia (intensidad) | RAIN_ADC_DRY | 4000 | lectura ADC en seco (alto) para mapear a 0% mojado |
|  | RAIN_ADC_WET | 1200 | lectura ADC muy mojado (bajo) para mapear a 100% mojado |
|  | RAIN_HOLD_MS | 4000 ms | condición debe sostenerse 4 s para declarar riesgo |
|  | RAIN_RISK_PERCENT | 70 % | umbral de % de lluvia para riesgo si persiste hold |
| lluvia (binario) | RAIN_WET_ADC_THRESH | 1600 | promedio ADC < 1600 ⇒ mojado (con hold) |
| suelo (humedad) | SOIL_WET_ADC_CAP | 1800 | sensor capacitivo: ADC < 1800 ⇒ muy húmedo |
|  | SOIL_WET_ADC_RES | 2800 | sensor resistivo: ADC > 2800 ⇒ muy húmedo |
|  | SOIL_HOLD_MS | 5000 ms | requiere 5 s de humedad sostenida |
| vibración | VIB_WINDOW_MS | 2000 ms | ventana para contar pulsos |
|  | VIB_PULSES_RISK | 3 | ≥3 pulsos en 2 s ⇒ evento relevante |
|  | VIB_HOLD_MS | 3000 ms | mantiene riesgo 3 s tras evento |
| inclinación / IMU | TILT_ABS_DEG_THRESH | 12° | umbral de inclinación absoluta (roll o pitch relativos) |
|  | TILT_RATE_DEG_PER_H | 0.20 °/h | umbral de tasa de cambio lenta |
|  | SHOCK_G_THRESH | 0.80 g | desviación respecto a 1 g para shock/golpe |
|  | IMU_WARMUP_MS | 800 ms | calentamiento antes del baseline |
|  | IMU_BASELINE_MS | 2000 ms | duración de muestreo del baseline |
|  | RATE_MIN_DT_MS | 1000 ms | mínimo Δt entre estimaciones de tasa |
| buzzer | BUZZ_PERIOD_MS | 300 ms | beep on/off cada 300 ms solo en rojo |

#### Justificación de los umbrales

1. Humedad de suelo
Los sensores capacitivos miden la humedad del suelo mediante la constante dieléctrica del suelo, que cambia con la cantidad de agua presente. Son más resistentes a la corrosión y tienen una respuesta más estable frente a sales y condiciones variables del suelo. Los sensores resistivos dependen de la conductividad eléctrica: en suelo húmedo la conductividad sube (resistencia baja) y en suelo seco baja. Estas diferencias justifican usar distintos umbrales (uno bajo para capacitivo, otro alto para resistivo) [6].

2. Sensores de lluvia
Módulos comunes como el YL-83 / FC-37 usan un comparador que produce una salida digital/lógica cuando la placa se moja, y también salida analógica que varía con gotas o cantidad de agua. La señal analógica en seco es alta y cae con precipitación. Para evitar falsos positivos causados por gotas aisladas o ruido, se introduce un período de tiempo mínimo (hold time) durante el cual la condición “mojado” debe mantenerse antes de declarar riesgo [4]. 

3. Vibración
Para distinguir vibraciones relevantes de ruido o eventos aislados, se usan ventanas de muestreo cortas (por ejemplo 2 segundos) y se exige un número mínimo de pulsos (por ejemplo ≥3) durante esa ventana. Esto permite filtrar vibraciones esporádicas que no implican riesgo. Luego se mantiene la señal de “vibración activa” un tiempo extra (hold) para que el sistema considere la vibración en la decisión de riesgo.  

4. Inclinación
   - Los sensores IMU como MPU6050 miden aceleraciones en los ejes: cuando el vector total de aceleración difiere mucho de 1 g, puede indicar choque o movimiento brusco. Esa desviación se usa como umbral de “shock” [5].

   - Los rangos de acelerómetro del MPU6050 pueden configurarse en ±2g, ±4g, ±8g, etc. Para detectar choques más suaves, un umbral de ~0.8 g de desviación con respecto a gravedad es razonable. Referencia: especificaciones del MPU-6000/MPU-6050, sección de detección de movimiento (“Motion Interrupt / Motion Detection”) permiten configurar umbrales de aceleración y duración para distinguir movimiento significativo [5].
 
   - En cuanto al ángulo absoluto, sirve para detectar inclinaciones físicas del objeto o subsuelo, útiles en monitoreo y alertas de deslizamiento. La tasa de cambio (por ejemplo 0.20 °/hora) permite detectar movimientos lentos de “fluencia” o deformación progresiva, aún sin grandes ángulos instantáneos. En varios estudios de monitoreo de deslizamientos se usa la inclinación y su velocidad como indicadores tempranos, aunque los valores exactos dependen del terreno y la sensibilidad del sensor [11].

5. Períodos de hold (persistencia temporal)
Se usan para lluvia, suelo, vibración: asegurar que la condición que indica riesgo se mantenga un cierto tiempo antes de disparar alerta. Esto mitiga ruido, fluctuaciones rápidas, gotas aisladas, variaciones del ADC, etc. En dispositivos de medición ambiental o de sensores baratos es una práctica estándar.

### Código de medición y procesamiento
En este proyecto los sensores entregan valores que suelen variar mucho por ruido eléctrico y condiciones del entorno. Para poder usar esas lecturas de manera confiable se definen parámetros de calibración y también se aplican técnicas de suavizado que reducen las variaciones rápidas.  

A continuación se analiza el código que corresponde a cada uno de los diferentes sensores: lluvia, humedad de suelo, inclinación y vibración. En cada caso se establecen valores de referencia y una lógica para transformar la lectura del sensor en un dato más claro como un porcentaje o una señal de riesgo. Además se analiza el código del dashboard y servidor embebido.

Además se usa una estructura llamada RunnningAverage, extraído de la librería RunningAvergae.h, que implementa un promedio móvil simple. Esta guarda las últimas N (en este caso 10) lecturas en un arreglo circular, mantiene la suma y devuelve el promedio actualizado en cada nueva entrada. Con esto se eliminan picos de ruido y se obtiene un valor más estable para la toma de decisiones [8].  

``` cpp
#include "movingAvg.h" 

//---- Promedios móviles usando movingAvg
movingAvg rainAvg(10, true);   // “interval”=10 lecturas; “avoidDivByZero”=true para que getAvg() antes de tener datos regrese 0
movingAvg soilAvg(10, true);
``` 

#### Lluvia
Estos fragmentos de código forman parte de el sistema de detección de lluvia mediante el Raindrops Detector [4], y cada bloque cumple una función específica dentro del proceso: calibración, cálculo de humedad y evaluación del riesgo de lluvia.

#### Humedad del suelo

#### Vibración

#### Inclinación

#### Servidor embebido

#### Dashboard

### Combinación de señales

### Librerías
_Resumen_: A continuación se listan las librerías empleadas y su rol principal en el sistema (conectividad, sensores, visualización y procesamiento).

* `WiFi.h` (ESP32 Arduino Core) — Manejo de la pila Wi-Fi (STA) para conectividad 802.11.
* `WebServer.h` — Servidor HTTP/1.1 embebido para exponer `/`, `/data.json`, `/silence`, `/calibrate`.
* `Wire.h` — Control del bus **I²C** hardware (MPU6050 en SDA=21, SCL=22).
* `U8g2lib.h` — Render en OLED SSD1306; aquí usa **I²C por software** (SCL=26, SDA=25).
* `Adafruit_MPU6050.h` + `Adafruit_Sensor.h` — Driver y abstracción de la IMU **MPU-6050** (lecturas por I²C).
* `movingAvg.h` — Filtro de **promedio móvil** para suavizado de señales (lluvia/suelo).
* `driver/adc.h` + `esp_adc_cal.h` (ESP-IDF) — Control/Calibración del ADC del ESP32.

### Interfaces
_Resumen_: Se describen las interfaces de comunicación y hardware utilizadas (red, web, buses, GPIO, temporizadores), con los pines y puntos clave para integrar sensores/actuadores y el dashboard web.

* Wi-Fi (IEEE 802.11) – Modo STA  
  Conexión a WLAN y servicio del dashboard vía HTTP en el puerto 80.  
  _Código:_ `WiFi.mode(WIFI_STA); WiFi.begin(...);`

* HTTP/1.1 sobre TCP/IP
  API local simple:  
  `GET /` (dashboard HTML), `GET /data.json` (telemetría JSON),  
  `POST /silence?ms=...` (silenciar buzzer/LEDs), `POST /calibrate` (recalibrar IMU).  
  _Código:_ `WebServer server(80); server.on(...);`

* I²C (Inter-IC)
  - I²C hardware para IMU: `Wire.begin(21,22);` (SDA=21, SCL=22).  
  - I²C software para OLED (U8g2): `..._SW_I2C(..., 26, 25, ...)` (SCL=26, SDA=25).

* GPIO + ISR (vibración)
  Detección de pulsos digitales con interrupción externa:  
  `attachInterrupt(digitalPinToInterrupt(PIN_VIB_DO), vibISR, RISING);`

* Temporizador hardware + ISR (muestreo determinista)  
  Dispara cada **50 ms** (20 Hz) una bandera `sampleFlag` para leer ADC e IMU.  
  _Código:_ `timerBegin(...); timerAttachInterrupt(...);`

* ADC (sensores analógicos)
  Lluvia en `PIN_RAIN_AO=34` y suelo en `PIN_SOIL_AO=35`, resolución 12 bits y atenuación 11 dB.  
  _Código:_ `analogReadResolution(12); analogSetPinAttenuation(..., ADC_11db);`

* GPIO (actuadores)  
  LEDs (rojo/amarillo/verde) y buzzer con control activo-bajo/alto vía helper `BUZZER_WRITE()`.

* UART (Serial)  
  Logs a 115200 bps y comando `c` para recalibración manual.  
  _Código:_ `Serial.begin(115200);`

---

# Experimentación
## Configuración experimental
### Simulación
Para la simulación se opto utilizar la aplicación wokwi, por medio de esta se verificaron conexiones y funcionalidades básicas del dispositivo. Infortunadamente, no todos los ocmponentes utilizados se encontaban en la aplicación. Asimismo la conectividad estaba bloqueada detrás de un aplicación de pago, se intentó mediante una aplicación tercera y Windows Defender alertó por su uso. Por ello se utilizaron los sensores y componentes que se encontraron.
<img width="840" height="643" alt="image" src="https://github.com/user-attachments/assets/1af66f2b-1ce0-4e6d-b284-4e7dd869f633" />

## Física
Para la experimentación física se realizó una maqueta con el fin de simular los movimientos de inclinación de tierra. Al tirar de la parte de atrás se sube la plataforma haciendo que la tierra se mueva y el dispositivo IoT detecte las variables planteadas.

<img width="600" height="1000" alt="image" src="https://github.com/user-attachments/assets/da5be759-65c9-4ffa-9f63-24e567ceebd3" />
<img width="600" height="1000" alt="image" src="https://github.com/user-attachments/assets/2f2a0087-a550-4ec8-97e8-e27ac1365c7a" />
<img width="600" height="1000" alt="image" src="https://github.com/user-attachments/assets/e9e93f10-4dfa-48b2-93fc-cf6f205b6303" />

## Resultados
El dispositivo IoT se conecta a un punto de acceso inalámbrico creado desde un teléfono celular, lo que permite establecer la comunicación sin necesidad de una red fija o infraestructura adicional. Una vez dentro de esta red, cualquier dispositivo conectado podrá acceder a la página web alojada en la dirección IP 172.20.10.10, la cual actúa como interfaz principal del sistema. En esta página se recopilan los datos enviados por el dispositivo y se presentan de manera clara y dinámica a través de gráficas interactivas, lo que facilita su interpretación y análisis en tiempo real.

La transmisión de la información se realiza mediante el formato de texto JSON. Gracias a este formato, los datos pueden ser procesados eficientemente por la página web, transformándose en representaciones gráficas que proporcionan al usuario una visión inmediata del comportamiento y estado de las variables monitoreadas. En conjunto, este esquema de conexión y visualización convierte al sistema en una solución práctica y accesible para la recolección, gestión y análisis de información en entornos de red local.

## Análisis de resultados

El sistema IoT cumplió con los objetivos principales de conectividad y visualización. La ESP32 alojó un servidor web en la IP 172.20.10.10, accesible desde cualquier dispositivo conectado al punto de acceso del celular. Esto permitió consultar en tiempo real los datos enviados en formato JSON y graficarlos dinámicamente en un dashboard sencillo, garantizando una interpretación clara de las variables medidas.

En las pruebas, los sensores respondieron de manera coherente a los estímulos simulados en la maqueta, activando alarmas y actualizando el tablero en tiempo real. Esto confirmó la pertinencia de la lógica de umbrales y la capacidad del sistema para detectar condiciones de riesgo con buena precisión, aunque el uso de sensores económicos generó cierto nivel de ruido y la conectividad dependió de la estabilidad del punto de acceso móvil.

Entre las limitaciones más relevantes se identificó la necesidad de optimizar el software para evitar fragmentación de código, así como mejorar el cableado interno del prototipo para aumentar confiabilidad y mantenimiento. Aun con estas dificultades, el dispositivo demostró ser una solución funcional y escalable, que puede evolucionar con sensores de mayor precisión e infraestructura de red más robusta.

---

# Retos presentados
Al momento de programar la depuración del código se presentó mucho "código espagueti" donde programabamos y una vez funcional un código cambiado no se eliminaban los módulos editados, causando caos en el código. Además al reducir el tamaño del dispositivo se complicó el orden de los cables, un aspecto a mejorar en el dispositivo. La cuestión de falsos positivos fue importante durante la experimentación pero se pudo corregir mediante múltiples pruebas.Otro de los retos que se presentaron fue la optimización de datos, es decir, el poder activar el silenciado y transmitir los datos captados de forma eficiente. 

---

# Autoevaluación del protócolo de pruebas

---

# Conclusiones

---

# Anexos
## Código fuente
## UML

![Derrumbes UML](https://github.com/user-attachments/assets/658b76ed-9040-4d13-a5f1-21f76b849682)

## Diagrama de bloques

<img width="663" height="1552" alt="Diagrama de bloques" src="https://github.com/user-attachments/assets/7039fd03-b654-48e4-86b1-7705a0436e5a" />

## Esquemáticos de interconexión

<img width="1350" height="850" alt="Diagrama de conexion" src="https://github.com/user-attachments/assets/bcacb734-1f38-4bfe-955c-479742dafdf7" />


---

# Referencias
[1] “ESP32 Web Server - Arduino IDE | Random Nerd Tutorials,” Jul. 16, 2018. https://randomnerdtutorials.com/esp32-web-server-arduino-ide/

‌[2] S. Hao, W. Hao, J. Fu, F. Jiang, y Q. Zhang, “Landslide Monitoring and Early Warning System based on Edge Computing,” IOP Conf. Ser.: Earth Environ. Sci., vol. 861, no. 4, Art. no. 042056, 2021, doi: 10.1088/1755-1315/861/4/042056.

[3] S. Bagwari, A. Gehlot, R. Singh, N. Priyadarshi, and B. Khan, “Low-Cost Sensor-Based and LoRaWAN Opportunities for Landslide Monitoring Systems on IoT Platform: A Review,” IEEE Access, vol. 10, pp. 7107–7127, 2022, doi: https://doi.org/10.1109/access.2021.3137841.

[4] “Guide for Rain Sensor FC-37 or YL-83 with Arduino | Random Nerd Tutorials,” Jul. 14, 2016. https://randomnerdtutorials.com/guide-for-rain-sensor-fc-37-or-yl-83-with-arduino/

[5] “Tutorial MPU6050, Acelerómetro y Giroscopio,” Naylamp Mechatronics - Perú. https://naylampmechatronics.com/blog/45_tutorial-mpu6050-acelerometro-y-giroscopio.html

[6] Play with Circuit, “Interfacing Soil Moisture Sensor With Arduino,” Medium, Jul. 24, 2024. https://medium.com/@playwithcircuit/interfacing-soil-moisture-sensor-with-arduino-be0e491b1a05 (accessed Sep. 22, 2025).

[7] “Lección 24: Módulo Sensor de Vibración (SW-420) — documentación de SunFounder Universal Maker Sensor Kit -,” Sunfounder.com, 2025. https://docs.sunfounder.com/projects/umsk/es/latest/03_esp32/esp32_lesson24_vibration_sensor.html#esp32-lesson24-vibration-sensor (accessed Sep. 22, 2025).

[8] JChristensen, “GitHub - JChristensen/movingAvg: A simple Arduino library for calculating moving averages.,” GitHub, Nov. 04, 2024. https://github.com/JChristensen/movingAvg

[9] “ESP32 Useful Wi-Fi Library Functions (Arduino IDE) | Random Nerd Tutorials,” Feb. 12, 2021. https://randomnerdtutorials.com/esp32-useful-wi-fi-functions-arduino/

[10] L. Llamas, “What are and how to use interrupts in Arduino,” Luis Llamas, Apr. 28, 2016. https://www.luisllamas.es/en/what-are-how-use-arduino-interrupts/ (accessed Sep. 23, 2025).
‌
[11] M. Fukuhara, T. Uchimura, L. Wang, S. Tao, and J. Tang, “Study on the Prediction of Slope Failure and Early Warning Thresholds Based on Model Tests,” Geotechnics, vol. 4, no. 1, pp. 1–17, Dec. 2023, doi: https://doi.org/10.3390/geotechnics4010001.
‌
‌
‌