# Motivación
La motivación del proyecto es contar con una alerta temprana de deslizamientos que funcione aun sin internet. En muchas zonas rurales la conexión falla y depender de la nube agrega retrasos y riesgos. Con un ESP32 y un servidor embebido el procesamiento ocurre en el lugar. Las alertas son rápidas y visibles. El dashboard está disponible dentro de la red local de la Alcaldía para quienes lo necesitan.

También buscamos una solución de bajo costo y fácil de instalar. Así puede adoptarse en comunidades con pocos recursos. El proyecto además fortalece el aprendizaje en sensores, programación con interrupciones, fusión de datos y creación de interfaces simples. La base es escalable para añadir mejores sensores, mejores filtros y un enlace externo opcional sin perder la autonomía local.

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
Durante la fase previa del challenge se creó un dispositivo IoT con el objetivo de captar diferentes variables del ambiente como la humedad del suelo, la lluvia, la inclinación del suelo y las vibraciones mediante sensores como el Raindrop Detector [4], MPU6050 (acelerómetro) [5] , FC-28 (humedad del suelo) [6] y el SW-420 (vibración) [7]. En contraste con la fase anterior, ahora la medida de las variables se hacen en ISR (Interrupt service routine) para mejorar el rendimiento del programa y asegurando que las mediciones se tomen en tiempo real, es decir, cuando un pin detecte input toma la medida imediatamente a través de un ISR [10]. A partir de los datos captados mediante los sensores se implementó una lógica de fusión que compara y combina las variables para determinar el nivel de alerta que se va a emitir. Todas las alertas de esta primera fase eran "in situ", es decir, en el lugar de la medida. En este caso se implementaron alertas de color mediante luces LED (roja, amarilla y verde, dependiendo de el nivel de alerta) y un buzzer para complementar la alerta visual, además la representación visual de las variabes mediante una pantalla OLED. Posterior se determinó el uso de la ESP-32 en modo STA (station mode) [9], de esta manera la ESP-32 tiene la capacidad de acceder a la WLAN de la Alcaldía (simulada con el hotspot móvil) y así solo los usuarios conectados direactamente a la red de la Alcaldía pueden acceder al dashboard ya que este se aloja en un servidor embebido dentro de la ESP-32. Todo el tema web funcionara mediante HTTP y handlers que manejen los eventos como el silenciado y el recibimiento de datos.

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

#### Módulo lluvia

Realiza la lectura analógica del sensor de lluvia, aplica un promedio móvil (movingAvg) para suprimir ruido y ofrece dos modos de interpretación: binario (mojado/seco por umbral ADC) o intensidad porcentual 0–100% mapeada entre “seco” y “mojado”. Se utiliza una ventana de persistencia (hold) para no declarar “riesgo por lluvia” ante flujos transitorios de ruido o salpicaduras.

#### Módulo humedad del suelo

Lee el sensor de humedad de suelo (capacitivo o resistivo), suaviza con un promedio móvil y determina condición de “muy húmedo” mediante umbral y persistencia temporal. Esto ayuda a filtrar eventos espurios y a robustecer la señal.

#### Módulo vibración

Cuenta pulsos por interrupción (ISR mínima que solo incrementa un contador) y evalúa la actividad por ventanas deslizantes: cada cierto intervalo se “toma foto” de cuántos pulsos hubo, y si supera un umbral se considera activa durante un periodo de “hold”. Así se detectan vibraciones sostenidas y se evita sensibilidad excesiva a picos aislados.

#### Módulo inclinación

Usa la IMU (MPU6050) para calcular roll y pitch relativos a un baseline calibrado en reposo. Para estimar la “tasa de inclinación” (deg/h) se aplica un filtro EMA a los ángulos y una derivada por ventana fija, con deadband para pequeñas fluctuaciones. El módulo también detecta “choque” por desviación de 1g en el módulo de aceleración.
Es tolerante a la ausencia de IMU: si no se detecta, no bloquea la ejecución y se simula una lectura estática.

#### Módulo server embebido

Configura WiFi en modo estación (STA) y monta un servidor HTTP con tres rutas:

/ sirve el dashboard (HTML/JS/CSS).

/state.json entrega un snapshot ligero del estado (aprox. 5 Hz) generado en el loop.

/silence aplica de inmediato el silencio (10 s) a nivel de hardware.

#### Módulo dashboard

Dashboard de una sola página: pinta KPIs, gráficas tipo sparkline [13] y cajas de históricos debajo de cada gráfica, siguiendo el mismo estilo y formato de tu ejemplo. El cliente hace polling periódico a /state.json. Al pulsar “Silenciar 10 s”, aborta el polling en curso para priorizar la llamada a /silence y, tras una breve pausa, retoma el polling.

#### Módulo combinación de señales y silencio

Fusiona los riesgos elementales (lluvia, suelo, vibración, inclinación) en un nivel de alerta: 0=VERDE, 1=AMARILLA, 2=ROJA, con lógica simple por conteo. Controla LEDs y buzzer (parpadeo solo en ROJO). Si el sistema está en “silencio”, fuerza siempre “solo LED VERDE” y buzzer apagado, independientemente de los riesgos crudos. Incluye el handler /silence con acción inmediata en hardware. Además para priorizar el silencio se utiliza AbortController() [12] el cual permite acabar con cualquier web request presente, en este caso el request de las variables al dispositivo IoT.

#### Módulo JSON y HTTP

Genera a ~5 Hz un JSON compacto con el estado actual y lo expone por /state.json. En el loop se atiende server.handleClient() muy frecuentemente para minimizar la latencia del endpoint /silence.

### Librerías
_Resumen_: A continuación se listan las librerías empleadas y su rol principal en el sistema (conectividad, sensores, visualización y procesamiento).

* `WiFi.h` (ESP32 Arduino Core) — Manejo de la pila Wi-Fi (STA) para conectividad 802.11. [14]
* `WebServer.h` — Servidor HTTP/1.1 embebido para exponer `/`, `/data.json`, `/silence`, `/calibrate`. [15]
* `Wire.h` — Control del bus **I²C** hardware (MPU6050 en SDA=21, SCL=22). [16]
* `U8g2lib.h` — Render en OLED SSD1306; aquí usa **I²C por software** (SCL=26, SDA=25). [17]
* `Adafruit_MPU6050.h` + `Adafruit_Sensor.h` — Driver y abstracción de la IMU **MPU-6050** (lecturas por I²C). [18]
* `movingAvg.h` — Filtro de **promedio móvil** para suavizado de señales (lluvia/suelo). [8]
* `driver/adc.h` + `esp_adc_cal.h` (ESP-IDF) — Control/Calibración del ADC del ESP32. [19]

### Interfaces
_Resumen_: Se describen las interfaces de comunicación y hardware utilizadas (red, web, buses, GPIO, temporizadores), con los pines y puntos clave para integrar sensores/actuadores y el dashboard web.

* Wi-Fi (IEEE 802.11) – Modo STA  
  Conexión a una WLAN en modo estación y servicio del dashboard vía HTTP en el puerto 80 [21].

* HTTP/1.1 sobre TCP/IP  
  API local:  
  `GET /` (dashboard HTML), `GET /data.json` (telemetría JSON),  
  `POST /silence?ms=...` (silenciar buzzer/LEDs), `POST /calibrate` (recalibrar IMU).  
  Implementado con el servidor HTTP del ESP32 (Arduino core) [22].

* I²C (Inter-IC)  
  - I²C hardware para IMU: `Wire.begin(21,22);` (SDA=21, SCL=22), pines configurables en el core Arduino-ESP32 [23].  
  - I²C por software para OLED (U8g2): constructor SW_I2C con `SCL=26`, `SDA=25` según la referencia de U8g2 [24].

* GPIO + ISR (vibración)  
  Detección de pulsos digitales con interrupción externa mediante `attachInterrupt(pin, isr, mode)`; modos RISING/FALLING/CHANGE soportados en Arduino-ESP32 [25].

* Temporizador hardware + ISR (muestreo determinista)  
  Temporizador periférico configurado con `timerBegin`, `timerAttachInterrupt`, `timerAlarmWrite` para disparar cada 50 ms (20 Hz) una bandera `sampleFlag` que sincroniza la lectura de ADC e IMU [26].

* ADC (sensores analógicos)  
  Lluvia en `PIN_RAIN_AO=34` y suelo en `PIN_SOIL_AO=35`. GPIO 32–39 pertenecen a ADC1; resolución de 12 bits y soporte de atenuación (p. ej., 11 dB) con calibración mediante `esp_adc_cal` [27].

* GPIO (actuadores)  
  LEDs (rojo/amarillo/verde) y buzzer con control activo-bajo/alto vía utilitarios del proyecto.

* UART (Serial)  
  Logs a 115200 bps y comando `c` para recalibración manual; uso del periférico UART del ESP32 conforme a la guía de ESP-IDF [20].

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

# Conclusiones
La solución con servidor embebido en la ESP32 cumplió el objetivo de ofrecer conectividad local y visualización en tiempo casi real sin depender de la nube, lo que favorece la resiliencia en entornos con conectividad limitada. La fusión de señales con umbrales y periodos de persistencia, junto con promedios móviles y ventanas para vibración, redujo falsos positivos y permitió alertas coherentes en las pruebas. La estimación de orientación y tasa de cambio con la IMU amplió la detección a movimientos lentos y choques, mientras que la doble notificación en sitio y en el dashboard mejoró la consciencia situacional. Persisten límites derivados de sensores económicos y recursos de la ESP32, así como la dependencia de la WLAN para acceso concurrente, pero el diseño demostró ser funcional, escalable y alineado con criterios básicos de seguridad, usabilidad y compatibilidad. Se identificaron mejoras necesarias en ordenamiento del cableado y refactorización del software para elevar mantenibilidad y confiabilidad, dejando una base reproducible para evolucionar hacia sensores de mayor precisión y despliegues de campo.

---

# Anexos
## Código fuente

```cpp
/*
  ESP32 – Alerta de deslizamientos (IMU, lluvia, suelo, vibración)
  ----------------------------------------------------------------------------
  - Dashboard web sin recarga (canvas + cajas de históricos bajo cada gráfica)
  - Silencio prioritario: al pulsar "Silenciar 10 s" (GET /silence)
  - Sensores: lluvia (ADC), suelo (ADC), vibración (digital), inclinación (IMU)
  - Exporta estado liviano en /state.json (≈5 Hz), sin recargar la página
  ----------------------------------------------------------------------------
*/

#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include <Adafruit_MPU6050.h>
#include <Adafruit_Sensor.h>
#include <U8g2lib.h>
#include <movingAvg.h>
#include <math.h>

//=============================================================================
// 1) CONFIGURACIÓN GENERAL (WiFi, pines, constantes, filtros)
//=============================================================================

//--- WiFi (STA) ---------------------------------------------------------------
#define WIFI_SSID "Juandi"
#define WIFI_PASS "12345678"

//--- Sensores/Umbrales --------------------------------------------------------
#define RAIN_MODE_BINARY 0            // 0=intensidad %, 1=binario
enum SoilType { CAPACITIVE, RESISTIVE };
const SoilType SOIL_SENSOR_TYPE = CAPACITIVE;

//--- Pines (ESP32 DevKit V1) --------------------------------------------------
const int PIN_RAIN_AO    = 34;
const int PIN_SOIL_AO    = 35;
const int PIN_VIB_DO     = 4;
const int PIN_LED_RED    = 12;
const int PIN_LED_YELLOW = 13;
const int PIN_LED_GREEN  = 27;
const int PIN_BUZZER     = 14;

//--- Buzzer activo-bajo -------------------------------------------------------
#define BUZZER_ACTIVE_LOW 1
inline void BUZZER_WRITE(bool on){ digitalWrite(PIN_BUZZER, BUZZER_ACTIVE_LOW ? !on : on); }
inline void BUZZER_OFF(){ BUZZER_WRITE(false); }
inline void BUZZER_ON(){  BUZZER_WRITE(true);  }

//--- Objetos de hardware/librerías -------------------------------------------
Adafruit_MPU6050 mpu;
U8G2_SSD1306_128X64_NONAME_F_SW_I2C oled(U8G2_R0, 26, 25, U8X8_PIN_NONE);

//--- Promedios móviles (ruido ADC) -------------------------------------------
movingAvg rainAvg(10), soilAvg(10);

//--- Umbrales de lluvia y suelo ----------------------------------------------
int RAIN_ADC_DRY = 4000;                // lluvia: seco ≈ alto ADC
int RAIN_ADC_WET = 1200;                // lluvia: muy mojado ≈ bajo ADC
const uint32_t RAIN_HOLD_MS = 4000;     // persistencia para marcar riesgo
const int RAIN_WET_ADC_THRESH = 1600;   // umbral binario

const int SOIL_WET_ADC_CAP = 1800;      // suelo capacitivo: <1800 muy húmedo
const int SOIL_WET_ADC_RES = 2800;      // suelo resistivo:  >2800 muy húmedo
const uint32_t SOIL_HOLD_MS = 5000;

//--- Vibración (ventanas deslizantes) ----------------------------------------
volatile uint32_t vibPulses = 0;        // ISR mínima: solo cuenta pulsos
void IRAM_ATTR vibISR(){ vibPulses++; }
const uint32_t VIB_WINDOW_MS=2000;
const uint32_t VIB_PULSES_RISK=3;
const uint32_t VIB_HOLD_MS=3000;

//--- Inclinación / tasa robusta ----------------------------------------------
float ROLL_OFFS=0.0f, PITCH_OFFS=0.0f;  // baseline de orientación
const float TILT_ABS_DEG_THRESH = 12.0f;
const float TILT_RATE_DEG_PER_H  = 5.0f;
const float SHOCK_G_THRESH       = 0.80f;
const uint32_t IMU_WARMUP_MS     = 800;
const uint32_t IMU_BASELINE_MS   = 2000;

const uint32_t RATE_WIN_MS        = 5000;    // ventana para derivada
const float    ANGLE_DEADBAND_DEG = 0.05f;   // ignora saltos muy pequeños
const float    EMA_TAU_MS         = 4000.0f; // constante tiempo EMA (ms)

//=============================================================================
// 2) ESTADO DE EJECUCIÓN (timers, flags, salidas, variables expuestas)
//=============================================================================

//--- Buzzer (parpadeo solo en ROJO) ------------------------------------------
bool buzzerOn=false;
unsigned long lastBuzzToggle=0;
const uint32_t BUZZ_PERIOD_MS=300;

//--- Muestreo por timer HW (ISR mínima: flag) --------------------------------
hw_timer_t* sampleTimer=nullptr;
volatile bool sampleFlag=false;
void IRAM_ATTR onSampleTimer(){ sampleFlag=true; }

//--- Variables de muestreo ----------------------------------------------------
int   rainRaw=0, soilRaw=0;
float rainAvgVal=0.0f, soilAvgVal=0.0f;
sensors_event_t lastA,lastG,lastT;

//--- Tasa de inclinación (estado de filtro) ----------------------------------
static float g_tiltRateDegPerHour=0.0f;
static float emaRoll=0.0f, emaPitch=0.0f;
static bool  emaInit=false;
static unsigned long lastEmaMs=0, lastRateWinTick=0;
static float lastEmaRoll=0.0f, lastEmaPitch=0.0f;

//--- Ventana de silencio (fin en millis) -------------------------------------
volatile unsigned long silenceUntil=0;

//--- Servidor HTTP y estado actual exportado ---------------------------------
WebServer server(80);

volatile int   cur_rainRaw=0, cur_soilRaw=0;
volatile float cur_rainPct=0.0f, cur_rollRel=0.0f, cur_pitchRel=0.0f, cur_tiltRate=0.0f;
volatile bool  cur_rainRisk=false, cur_soilRisk=false, cur_vibRisk=false, cur_tiltRisk=false, cur_shock=false;
volatile uint8_t  cur_alert=0; // 0=VERDE, 1=AMARILLA, 2=ROJA
volatile uint32_t cur_vibLastWin=0;

//--- Snapshot JSON para /state.json (ligero ~5 Hz) ---------------------------
static String lastStateJson;
unsigned long lastStateMs=0;
const uint32_t STATE_PERIOD_MS=200; // 5 Hz

//--- Utilidades internas ------------------------------------------------------
inline bool wrapAfter(unsigned long t){ return (long)(t - millis()) > 0; }
float clampf(float v, float lo, float hi){ return (v<lo)?lo:((v>hi)?hi:v); }
void computeAngles(const sensors_event_t& a, float& rollDeg, float& pitchDeg){
  float ax=a.acceleration.x, ay=a.acceleration.y, az=a.acceleration.z;
  rollDeg  = atan2f(ay, az) * 180.0f / PI;
  pitchDeg = atan2f(-ax, sqrtf(ay*ay + az*az)) * 180.0f / PI;
}
float mapWetPercentFromADC(int adc, int dryADC, int wetADC){
  if(wetADC>=dryADC) wetADC=dryADC-1;
  adc=constrain(adc, wetADC, dryADC);
  float pct=(float)(dryADC - adc) / (float)(dryADC - wetADC) * 100.0f;
  return clampf(pct, 0, 100);
}
void calibrateIMU(){
  // Toma baseline de roll/pitch en reposo. Reinicia filtros de tasa.
  Serial.println("Calibrando IMU...");
  unsigned long t0=millis(); while(millis()-t0<IMU_WARMUP_MS){ delay(5); }
  const int N=200; double sumR=0,sumP=0;
  for(int i=0;i<N;i++){
    sensors_event_t a,g,t; mpu.getEvent(&a,&g,&t);
    float r,p; computeAngles(a,r,p); sumR+=r; sumP+=p;
    delay(IMU_BASELINE_MS/N);
  }
  ROLL_OFFS=(float)(sumR/N); PITCH_OFFS=(float)(sumP/N);
  emaInit=false; g_tiltRateDegPerHour=0.0f;
}

//=============================================================================
// 3) INTERFAZ WEB: HTML (con gráficas y cajas de históricos)
//=============================================================================
static const char INDEX_HTML[] PROGMEM = R"HTML(
<!DOCTYPE html><html lang="es"><head><meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>IoT Deslizamientos</title>
<style>
:root{--bg:#0b0e10;--card:#12161a;--accent:#41d1b6;--ok:#18b26b;--warn:#f9c846;--danger:#ff5d57;--text:#e7eef5}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font-family:system-ui,Segoe UI,Roboto}
.header{padding:12px 16px;border-bottom:1px solid #1c2229;display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.badge{padding:4px 10px;border-radius:999px;font-weight:700}
.state-0{background:rgba(24,178,107,.15);color:var(--ok)}
.state-1{background:rgba(249,200,70,.15);color:var(--warn)}
.state-2{background:rgba(255,93,87,.15);color:var(--danger)}
.small{font-size:12px;color:#9fb1c4}
.btn{appearance:none;border:0;padding:8px 12px;border-radius:10px;color:#081217;background:var(--accent);font-weight:800;cursor:pointer}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px;padding:14px}
.card{background:var(--card);border:1px solid #1c2229;border-radius:14px;padding:12px}
.kpi{font-size:28px;font-weight:800;margin:6px 0}
canvas{width:100%;height:80px;background:linear-gradient(180deg,#12161a,#101418)}
/* Cajas de históricos bajo cada gráfica (como tu formato) */
.data{margin-top:8px;font-family:ui-monospace,Consolas,monospace;font-size:12px;
      background:#0e1318;border:1px solid #1d242c;border-radius:10px;padding:8px;
      max-height:120px;overflow:auto;white-space:nowrap}
@media (max-width:800px){.grid{grid-template-columns:1fr}}
</style>
</head><body>
  <div class="header">
    <strong>IoT Deslizamientos</strong>
    <span id="state" class="badge state-0">VERDE</span>
    <!-- (Se quitó la hora al lado del botón) -->
    <button id="silence" class="btn" title="Silenciar 10 s">Silenciar 10 s</button>
    <span id="silenceLeft" class="small"></span>
  </div>

  <div class="grid">
    <div class="card">
      <div class="kpi"><span id="rainPct">0</span>% lluvia — ADC <span id="rainRaw">0</span></div>
      <canvas id="cRain"></canvas>
      <div class="data" id="dRain"></div>
    </div>
    <div class="card">
      <div class="kpi">Suelo ADC <span id="soilRaw">0</span> — <span id="soilState">OK</span></div>
      <canvas id="cSoil"></canvas>
      <div class="data" id="dSoil"></div>
    </div>
    <div class="card">
      <div class="kpi"><span id="tiltRate">0.00</span>°/h — roll <span id="roll">0</span>°, pitch <span id="pitch">0</span>° — choque: <span id="shock">no</span></div>
      <canvas id="cTilt"></canvas>
      <div class="data" id="dTilt"></div>
    </div>
    <div class="card">
      <div class="kpi"><span id="vib">0</span> pulsos — <span id="vibState">OK</span></div>
      <canvas id="cVib"></canvas>
      <div class="data" id="dVib"></div>
    </div>
  </div>

<script>
//------------------ Referencias DOM ------------------
const S=s=>document.querySelector(s);
const stateEl=S("#state");
const btnSil=S("#silence");
const silInfo=S("#silenceLeft");
const rainPctEl=S("#rainPct"), rainRawEl=S("#rainRaw");
const soilRawEl=S("#soilRaw"), soilStateEl=S("#soilState");
const rollEl=S("#roll"), pitchEl=S("#pitch"), tiltRateEl=S("#tiltRate"), shockEl=S("#shock");
const vibEl=S("#vib"), vibStateEl=S("#vibState");
const cRain=S("#cRain"), cSoil=S("#cSoil"), cTilt=S("#cTilt"), cVib=S("#cVib");
const dRain=S("#dRain"), dSoil=S("#dSoil"), dTilt=S("#dTilt"), dVib=S("#dVib");

//------------------ Historial en cliente ------------------
const HIST_MAX=120; // ~2 minutos a 5 Hz dibujando, pero contenido es lo último recibido
const hist={rainPct:[], soilRaw:[], vib:[], tiltRate10:[], shock:[]};

//------------------ Control de polling (priorizar /silence) ------------------
let pollCtl = new AbortController();
let pollTimer = null;

//------------------ Graficación tipo sparkline ------------------
function drawSpark(canvas,data,min,max){
  const d=canvas.getContext("2d"), w=canvas.width=canvas.clientWidth, h=canvas.height=canvas.clientHeight;
  d.clearRect(0,0,w,h); if(!data.length) return;
  const n=data.length, dx=w/Math.max(1,n-1);
  d.beginPath();
  for(let i=0;i<n;i++){
    const v=data[i], t=(v-min)/(max-min||1), y=h - t*h, x=i*dx;
    i?d.lineTo(x,y):d.moveTo(x,y);
  }
  d.lineWidth=2; d.strokeStyle="#41d1b6"; d.stroke();
}

//------------------ Cajas de datos (históricos bajo cada gráfica) ------------------
function updateDataBox(box, arr, mapFn){
  const text = mapFn ? arr.map(mapFn).join(", ") : arr.join(", ");
  box.textContent = text;
  box.scrollLeft = box.scrollWidth;
}

//------------------ UI de estado/contador silencio ------------------
function setBadge(level){
  const names=["VERDE","AMARILLA","ROJA"], cls=["state-0","state-1","state-2"];
  stateEl.textContent=names[level]||"—";
  stateEl.className="badge "+(cls[level]||"state-0");
}
function setSil(ms){
  if(ms>0){ btnSil.disabled=true; silInfo.textContent="Silenciado: "+Math.ceil(ms/1000)+" s"; }
  else    { btnSil.disabled=false; silInfo.textContent=""; }
}
function clampLen(a,max){ while(a.length>max) a.shift(); }

//------------------ Pull periódico del estado ------------------
async function pullState(){
  try{
    const r=await fetch("/state.json",{cache:"no-store", signal: pollCtl.signal});
    const j=await r.json();

    // Estado global + silencio
    setBadge(j.alertEff);
    setSil(j.silenceLeft||0);

    // KPIs instantáneas
    rainPctEl.textContent = j.rainPct.toFixed(0);
    rainRawEl.textContent = j.rainRaw;
    soilRawEl.textContent = j.soilRaw;
    soilStateEl.textContent= j.soilRisk?"HÚMEDO (RIESGO)":"OK";
    rollEl.textContent    = j.rollRel.toFixed(1);
    pitchEl.textContent   = j.pitchRel.toFixed(1);
    tiltRateEl.textContent= j.tiltRate.toFixed(2);
    shockEl.textContent   = j.shock?"sí":"no";
    vibEl.textContent     = j.vibWin;
    vibStateEl.textContent= j.vibRisk?"ACTIVA":"OK";

    // Históricos en cliente (alimentan gráficas + cajas .data)
    hist.rainPct.push(Math.round(j.rainPct));
    hist.soilRaw.push(j.soilRaw);
    hist.vib.push(j.vibWin);
    hist.tiltRate10.push(Math.round(j.tiltRate*10));
    hist.shock.push(j.shock?1:0);
    clampLen(hist.rainPct,HIST_MAX); clampLen(hist.soilRaw,HIST_MAX);
    clampLen(hist.vib,HIST_MAX);     clampLen(hist.tiltRate10,HIST_MAX);
    clampLen(hist.shock,HIST_MAX);

  
    drawSpark(cRain, hist.rainPct, 0, 100);
    const minSoil=Math.min(...hist.soilRaw), maxSoil=Math.max(...hist.soilRaw);
    drawSpark(cSoil, hist.soilRaw, minSoil, maxSoil);
    drawSpark(cTilt, hist.tiltRate10, 0, Math.max(1,...hist.tiltRate10));
    drawSpark(cVib,  hist.vib, 0, Math.max(1,...hist.vib));

    // Cajas de históricos 
    updateDataBox(dRain, hist.rainPct);
    updateDataBox(dSoil, hist.soilRaw);
    updateDataBox(dTilt, hist.tiltRate10, v => (v/10).toFixed(1));
    updateDataBox(dVib,  hist.vib);
  }catch(e){ /* si fue abort() por prioridad de /silence, está OK */ }
}

//------------------ Control de ciclo de polling ------------------
function startPolling(){
  if(pollTimer) clearInterval(pollTimer);
  pollCtl = new AbortController();
  pollTimer = setInterval(pullState, 200); // ~5 Hz
  pullState();
}
function stopPolling(){
  try{ pollCtl.abort(); }catch(e){}
  if(pollTimer){ clearInterval(pollTimer); pollTimer=null; }
}

//------------------ Botón de silencio (prioritario) ------------------
btnSil.addEventListener("click", async ()=>{
  // Para priorizar /silence: detén y ABORTA cualquier /state.json en curso
  stopPolling();

  // Feedback local inmediato
  setBadge(0);
  setSil(10000);

  // Disparo del silencio en el firmware (GET para evitar preflight)
  try{ await fetch("/silence",{method:"GET", cache:"no-store"}); }catch(e){}

  // Reanuda polling tras breve margen
  setTimeout(startPolling, 120);
});

// Arranque del polling
startPolling();
</script>
</body></html>
)HTML";

//=============================================================================
// 4) HANDLERS HTTP (dashboard, estado, silencio)
//=============================================================================

void handleRoot(){
  // Sirve el HTML del dashboard. Se usa CONTENT_LENGTH_UNKNOWN para stream.
  server.setContentLength(CONTENT_LENGTH_UNKNOWN);
  server.send(200, "text/html; charset=utf-8", "");
  server.sendContent_P(INDEX_HTML);
  server.sendContent("");
}

void handleState(){
  // Entrega el último snapshot JSON generado por el loop (bajo carga es estable).
  server.sendHeader("Cache-Control","no-store");
  server.sendHeader("Connection","close");
  if(!lastStateJson.length()){
    server.send(200, "application/json; charset=utf-8", "{\"ts\":0}");
    return;
  }
  server.send(200, "application/json; charset=utf-8", lastStateJson);
}

void handleSilence(){
  // Silencio prioritario: fija ventana 10 s y actúa en HARDWARE al instante.
  const unsigned long ms=10000UL;
  silenceUntil = millis() + ms;

  // Efecto visible/sonoro inmediato: SOLO VERDE + buzzer OFF
  buzzerOn=false; BUZZER_OFF();
  digitalWrite(PIN_LED_RED,LOW);
  digitalWrite(PIN_LED_YELLOW,LOW);
  digitalWrite(PIN_LED_GREEN,HIGH);

  // Respuesta mínima y cierre de conexión (latencia baja)
  server.sendHeader("Cache-Control","no-store");
  server.sendHeader("Connection","close");
  server.send(204); // No Content
}
//===================== OLED =====================//
  void drawOLED(uint8_t alertEff, float rainPct, int soilRaw, float rollRel, float pitchRel, float tiltRate, uint32_t vibWin, bool shock){
    oled.clearBuffer(); oled.setFont(u8g2_font_6x12_tf);
    const char* st=(alertEff==2?"ROJA":(alertEff==1?"AMARILLA":"VERDE"));
    oled.setCursor(0,12); oled.print("Estado: "); oled.print(st);
    oled.setCursor(0,24); oled.print("Lluvia: "); oled.print((int)rainPct); oled.print("%");
    oled.setCursor(0,36); oled.print("Suelo ADC: "); oled.print(soilRaw);
    oled.setCursor(0,48); oled.print("Tilt r/p: "); oled.print(rollRel,1); oled.print("/"); oled.print(pitchRel,1); oled.print(" deg");
    oled.setCursor(0,60); oled.print("Rate: "); oled.print(tiltRate,2); oled.print("°/h  V:"); oled.print((unsigned long)vibWin);
    if(shock){ oled.drawBox(120,2,6,6); }
    oled.sendBuffer();
}


//=============================================================================
// 5) SETUP: pines, IMU, OLED, promedios, timer, WiFi, rutas web
//=============================================================================

void setup(){
  Serial.begin(115200); delay(150);

  //--- GPIO básicos -----------------------------------------------------------
  analogReadResolution(12);
  pinMode(PIN_LED_RED,OUTPUT); pinMode(PIN_LED_YELLOW,OUTPUT); pinMode(PIN_LED_GREEN,OUTPUT);
  pinMode(PIN_BUZZER,OUTPUT); BUZZER_OFF();
  pinMode(PIN_VIB_DO, INPUT_PULLDOWN);
  attachInterrupt(digitalPinToInterrupt(PIN_VIB_DO), vibISR, RISING);

  //--- IMU ---------------------------------------
  Wire.begin(21,22);
  Wire.setClock(400000);
  if (mpu.begin(0x68, &Wire) || mpu.begin(0x69, &Wire)) {
    mpu.setAccelerometerRange(MPU6050_RANGE_4_G);
    mpu.setGyroRange(MPU6050_RANGE_250_DEG);
    mpu.setFilterBandwidth(MPU6050_BAND_5_HZ);
    calibrateIMU();
  } else {
    Serial.println("IMU no detectada (0x68/0x69). Continuo sin IMU.");
  }

  //--- OLED: mensaje de inicio ------------------------------------------------
  oled.begin();
  oled.clearBuffer();
  oled.setFont(u8g2_font_6x10_tf);
  oled.drawStr(0, 12, "Sistema iniciado...");
  oled.sendBuffer();

  //--- Promedios móviles ------------------------------------------------------
  rainAvg.begin(); soilAvg.begin();

  //--- Timer de muestreo 20 Hz (ISR mínima -> flag) ---------------------------
  #ifndef ESP_ARDUINO_VERSION_MAJOR
    #define ESP_ARDUINO_VERSION_MAJOR 2
  #endif
  #if (ESP_ARDUINO_VERSION_MAJOR >= 3)
    sampleTimer = timerBegin(1000000);               // 1 MHz
    timerAttachInterrupt(sampleTimer, &onSampleTimer);
    timerAlarm(sampleTimer, 50000, true, 0);         // 50,000 us = 20 Hz
    timerStart(sampleTimer);
  #else
    sampleTimer = timerBegin(0, 80, true);           // 80 MHz/80 = 1 MHz
    timerAttachInterrupt(sampleTimer, &onSampleTimer, true);
    timerAlarmWrite(sampleTimer, 50000, true);       // 50,000 ticks
    timerAlarmEnable(sampleTimer);
  #endif

  //--- WiFi STA ---------------------------------------------------------------
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASS);

  //--- Rutas web --------------------------------------------------------------
  server.on("/",           HTTP_GET, handleRoot);
  server.on("/state.json", HTTP_GET, handleState);
  server.on("/silence",    HTTP_GET, handleSilence);
  server.begin();

  Serial.println("Listo: / (dashboard), /state.json (estado), /silence (silencio).");
}

//=============================================================================
// 6) LOOP: atender HTTP, muestrear sensores, calcular riesgos, actuar salidas,
//          emitir snapshot JSON y refrescar OLED
//=============================================================================

void loop(){
  // Atiende HTTP frecuentemente: baja latencia para /silence
  server.handleClient();

  // Recalibración manual (opcional) por Serial
  if(Serial.available()){
    char ch=Serial.read();
    if(ch=='c'||ch=='C'){ calibrateIMU(); }
  }

  //--- Disparo de muestreo por flag de ISR -----------------------------------
  bool doSample=false; if(sampleFlag){ sampleFlag=false; doSample=true; }
  if(doSample){
    // ADC (rápido)
    rainRaw=analogRead(PIN_RAIN_AO);
    soilRaw=analogRead(PIN_SOIL_AO);
    rainAvgVal=rainAvg.reading(rainRaw);
    soilAvgVal=soilAvg.reading(soilRaw);

    // IMU
    static bool imuChecked=false, imuOkCached=false;
    if(!imuChecked){
      sensors_event_t a,g,t; imuOkCached = mpu.getEvent(&a,&g,&t);
      imuChecked=true;
    }
    if(imuOkCached){ mpu.getEvent(&lastA,&lastG,&lastT); }
    else{
      lastA.acceleration.x=0; lastA.acceleration.y=0; lastA.acceleration.z=9.80665f;
      lastG.gyro.x=lastG.gyro.y=lastG.gyro.z=0; lastT.temperature=25.0f;
    }
  }

  // Espera primera muestra válida
  static bool haveSample=false; if(doSample) haveSample=true; if(!haveSample){ yield(); return; }

  //--- Cálculo de roll/pitch relativos al baseline ---------------------------
  float rollAbs,pitchAbs; computeAngles(lastA,rollAbs,pitchAbs);
  float rollRel=rollAbs-ROLL_OFFS, pitchRel=pitchAbs-PITCH_OFFS;

  //--- Tasa robusta (EMA + ventana) ------------------------------------------
  unsigned long nowMs=millis();
  if(!emaInit){
    emaRoll=rollRel; emaPitch=pitchRel; emaInit=true;
    lastEmaMs=nowMs; lastRateWinTick=nowMs;
    lastEmaRoll=emaRoll; lastEmaPitch=emaPitch; g_tiltRateDegPerHour=0.0f;
  }else{
    float dt_ms=(float)(nowMs-lastEmaMs); if(dt_ms<0) dt_ms=0;
    float alpha=1.0f-expf(-dt_ms/EMA_TAU_MS); if(alpha<0)alpha=0; if(alpha>1)alpha=1;
    emaRoll += alpha*(rollRel-emaRoll); emaPitch += alpha*(pitchRel-emaPitch); lastEmaMs=nowMs;
    if(nowMs-lastRateWinTick>=RATE_WIN_MS){
      float dR=fabsf(emaRoll-lastEmaRoll), dP=fabsf(emaPitch-lastEmaPitch);
      float dAng = dR>dP?dR:dP; if(dAng<ANGLE_DEADBAND_DEG) dAng=0;
      float win_s=(nowMs-lastRateWinTick)/1000.0f; if(win_s<0.001f) win_s=0.001f;
      g_tiltRateDegPerHour=(dAng/win_s)*3600.0f;
      lastRateWinTick=nowMs; lastEmaRoll=emaRoll; lastEmaPitch=emaPitch;
    }
  }

  //--- Choque (desviación de 1g) ---------------------------------------------
  float amag = sqrtf(lastA.acceleration.x*lastA.acceleration.x +
                     lastA.acceleration.y*lastA.acceleration.y +
                     lastA.acceleration.z*lastA.acceleration.z);
  bool shock=(fabsf(amag-9.80665f) > (SHOCK_G_THRESH*9.80665f));

  //--- Lluvia (modo binario o intensidad %) ----------------------------------
  bool rainRisk=false; float rainPct=0.0f;
  if(RAIN_MODE_BINARY){
    bool rainWetNow=(rainAvgVal<RAIN_WET_ADC_THRESH); static unsigned long rainSince=0;
    if(rainWetNow){ if(!rainSince) rainSince=nowMs; } else rainSince=0;
    rainRisk=(rainSince && nowMs-rainSince>=RAIN_HOLD_MS); rainPct=rainWetNow?100.0f:0.0f;
  }else{
    rainPct=mapWetPercentFromADC((int)rainAvgVal, RAIN_ADC_DRY, RAIN_ADC_WET);
    const float RAIN_RISK_PERCENT=70.0f; static unsigned long rainHighSince=0;
    bool highNow=(rainPct>=RAIN_RISK_PERCENT);
    if(highNow){ if(!rainHighSince) rainHighSince=nowMs; } else rainHighSince=0;
    rainRisk=(rainHighSince && nowMs-rainHighSince>=RAIN_HOLD_MS);
  }

  //--- Suelo ------------------------------------------------------------------
  static unsigned long soilWetSinceLocal=0;
  bool soilWetNow=(SOIL_SENSOR_TYPE==CAPACITIVE)?(soilAvgVal<SOIL_WET_ADC_CAP):(soilAvgVal>SOIL_WET_ADC_RES);
  if(soilWetNow){ if(!soilWetSinceLocal) soilWetSinceLocal=nowMs; } else soilWetSinceLocal=0;
  bool soilRisk=(soilWetSinceLocal && nowMs-soilWetSinceLocal>=SOIL_HOLD_MS);

  //--- Vibración (ventanas) ---------------------------------------------------
  static unsigned long lastVibSnapshotMs=0, vibActiveSince=0; static uint32_t lastVibPulseSnapshot=0;
  if(nowMs-lastVibSnapshotMs>=VIB_WINDOW_MS){
    uint32_t pulses=vibPulses-lastVibPulseSnapshot; lastVibPulseSnapshot=vibPulses; lastVibSnapshotMs=nowMs;
    if(pulses>=VIB_PULSES_RISK) vibActiveSince=nowMs; cur_vibLastWin=pulses;
  }
  bool vibRisk=(vibActiveSince && nowMs-vibActiveSince<=VIB_HOLD_MS);

  //--- Riesgo total -> nivel de alerta crudo ---------------------------------
  bool tiltRisk = (fabsf(rollRel)>=TILT_ABS_DEG_THRESH) ||
                  (fabsf(pitchRel)>=TILT_ABS_DEG_THRESH) ||
                  (g_tiltRateDegPerHour>=TILT_RATE_DEG_PER_H) ||
                  shock;

  uint8_t riskCount=(rainRisk?1:0)+(soilRisk?1:0)+(vibRisk?1:0)+(tiltRisk?1:0);
  bool red=(riskCount>=3), yellow=(!red && riskCount==2), green=(!red && !yellow);
  uint8_t alert = red?2:(yellow?1:0);

  //--- Publicación de valores actuales (para /state.json) --------------------
  cur_rainRaw=rainRaw; cur_soilRaw=soilRaw; cur_rainPct=rainPct;
  cur_rollRel=rollRel; cur_pitchRel=pitchRel; cur_tiltRate=g_tiltRateDegPerHour;
  cur_shock=shock; cur_rainRisk=rainRisk; cur_soilRisk=soilRisk; cur_vibRisk=vibRisk; cur_tiltRisk=tiltRisk; cur_alert=alert;

  //--- Salidas físicas (respetan silencio) -----------------------------------
  bool silenced = wrapAfter(silenceUntil);
  if(silenced){
    // Solo VERDE y buzzer OFF durante la ventana
    digitalWrite(PIN_LED_RED,LOW); digitalWrite(PIN_LED_YELLOW,LOW); digitalWrite(PIN_LED_GREEN,HIGH);
    buzzerOn=false; BUZZER_OFF();
  }else{
    if(red){
      digitalWrite(PIN_LED_RED,HIGH); digitalWrite(PIN_LED_YELLOW,LOW); digitalWrite(PIN_LED_GREEN,LOW);
      if(millis()-lastBuzzToggle>=BUZZ_PERIOD_MS){
        lastBuzzToggle=millis(); buzzerOn=!buzzerOn;
        if(buzzerOn) BUZZER_ON(); else BUZZER_OFF();
      }
    }else if(yellow){
      digitalWrite(PIN_LED_RED,LOW); digitalWrite(PIN_LED_YELLOW,HIGH); digitalWrite(PIN_LED_GREEN,LOW);
      buzzerOn=false; BUZZER_OFF();
    }else{
      digitalWrite(PIN_LED_RED,LOW); digitalWrite(PIN_LED_YELLOW,LOW); digitalWrite(PIN_LED_GREEN,HIGH);
      buzzerOn=false; BUZZER_OFF();
    }
  }

  //--- Snapshot JSON ligero para /state.json (~5 Hz) -------------------------
  if(millis()-lastStateMs>=STATE_PERIOD_MS){
    lastStateMs=millis();
    unsigned long now=millis();
    unsigned long silLeft = silenced? (silenceUntil-now):0;
    uint8_t alertEff      = silenced? 0 : cur_alert;

    String j; j.reserve(180);
    j += F("{\"ts\":"); j += String(now); // se mantiene en JSON 
    j += F(",\"alertEff\":"); j += String(alertEff);
    j += F(",\"silenceLeft\":"); j += String(silLeft);
    j += F(",\"rainPct\":"); j += String(cur_rainPct,1);
    j += F(",\"rainRaw\":"); j += String(cur_rainRaw);
    j += F(",\"soilRaw\":"); j += String(cur_soilRaw);
    j += F(",\"rollRel\":"); j += String(cur_rollRel,2);
    j += F(",\"pitchRel\":"); j += String(cur_pitchRel,2);
    j += F(",\"tiltRate\":"); j += String(cur_tiltRate,2);
    j += F(",\"shock\":"); j += (cur_shock?"true":"false");
    j += F(",\"vibWin\":"); j += String((unsigned long)cur_vibLastWin);
    j += F(",\"rainRisk\":"); j += (cur_rainRisk?"true":"false");
    j += F(",\"soilRisk\":"); j += (cur_soilRisk?"true":"false");
    j += F(",\"vibRisk\":"); j += (cur_vibRisk?"true":"false");
    j += F(",\"tiltRisk\":"); j += (cur_tiltRisk?"true":"false");
    j += F("}");
    lastStateJson=j;
  }

  //--- OLED (cadencia moderada) ----------------------------------------------
  static unsigned long lastOledMs=0;
  if(millis()-lastOledMs>=600){
    lastOledMs=millis();
    uint8_t alertEff = wrapAfter(silenceUntil)? 0 : cur_alert;
    drawOLED(alertEff, cur_rainPct, cur_soilRaw, cur_rollRel, cur_pitchRel, cur_tiltRate, cur_vibLastWin, cur_shock);
  }

  // Tiempo al servidor (ayuda a dar prioridad a /silence)
  server.handleClient();
  yield();
}
```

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

[12] “AbortController - Web APIs | MDN,” Mozilla.org, Sep. 17, 2025. https://developer.mozilla.org/en-US/docs/Web/API/AbortController (accessed Sep. 29, 2025).

[13] “How to Create Sparkline Charts with JS,” AnyChart News, Jan. 13, 2022. https://www.anychart.com/blog/2022/01/13/sparklines-javascript/ (accessed Sep. 29, 2025).

[14] Espressif Systems, “WiFi library (WiFi.h) — Arduino core for the ESP32,” GitHub repository. Disponible en: <https://github.com/espressif/arduino-esp32/blob/master/libraries/WiFi/src/WiFi.h>. Accedido: 29 Sep. 2025.

[15] Espressif Systems, “WebServer library (WebServer.h) — Arduino core for the ESP32,” GitHub repository. Disponible en: <https://github.com/espressif/arduino-esp32/blob/master/libraries/WebServer/src/WebServer.h>. Accedido: 29 Sep. 2025.

[16] Arduino, “Wire library (I2C),” documentación oficial. Disponible en: <https://www.arduino.cc/en/Reference/wire>. Accedido: 29 Sep. 2025.

[17] O. Kraus, “U8g2 — Universal Graphics Library for Monochrome Displays,” GitHub repository. Disponible en: <https://github.com/olikraus/u8g2>. Accedido: 29 Sep. 2025.

[18] Adafruit Industries, “Adafruit MPU6050 — Arduino library,” documentación y repositorio. Disponible en: <https://docs.arduino.cc/libraries/adafruit-mpu6050> y <https://github.com/adafruit/Adafruit_MPU6050>. Accedido: 29 Sep. 2025.

[19] Espressif Systems, “Analog to Digital Converter (ADC) — ESP32 API Reference (esp_adc_cal),” documentación oficial ESP-IDF. Disponible en: <https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/adc.html>. Accedido: 29 Sep. 2025.

[20] Espressif Systems, “UART — ESP-IDF API Reference,” disponible en: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/uart.html. Accedido: 29 Sep. 2025.

‌[21] Espressif Systems, “Wi-Fi — ESP-IDF Programming Guide (Station/AP/NAN),” disponible en: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/network/esp_wifi.html. Accedido: 29 Sep. 2025.

[22] Espressif Systems, “WebServer library (WebServer.h) — Arduino core for the ESP32,” disponible en: https://github.com/espressif/arduino-esp32/blob/master/libraries/WebServer/src/WebServer.h. Accedido: 29 Sep. 2025.

[23] Espressif Systems, “I2C — Arduino-ESP32 API (pins por defecto y setPins),” disponible en: https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html. Accedido: 29 Sep. 2025.

[24] O. Kraus, “u8g2reference — U8g2 (constructores HW/SW I2C y cableado),” disponible en: https://github.com/olikraus/u8g2/wiki/u8g2reference. Accedido: 29 Sep. 2025.

[25] Espressif Systems, “GPIO — Arduino-ESP32 (attachInterrupt y modos de interrupción),” disponible en: https://docs.espressif.com/projects/arduino-esp32/en/latest/api/gpio.html. Accedido: 29 Sep. 2025.

[26] Espressif Systems, “Timer — Arduino-ESP32 (timerBegin, timerAttachInterrupt, alarm),” disponible en: https://espressif-docs.readthedocs-hosted.com/projects/arduino-esp32/en/latest/api/timer.html. Accedido: 29 Sep. 2025.

[27] Espressif Systems, “Analog to Digital Converter (ADC) — ESP32 (canales ADC1, resolución y calibración),” disponible en: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/adc.html. Accedido: 29 Sep. 2025.

‌
‌
‌
‌