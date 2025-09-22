# Introducción
Durante esta etapa del challenge, se retomará el dispositivo IoT diseñado previamente y se le implementará la conectividad mediante un embedded server [1]. A través de este servidor, cualquier dispositivo conectado a la red local generada por la ESP-32 podrá acceder a un dashboard, el cual desplegará datos históricos recopilados por los sensores, información en tiempo real, notificaciones y una funcionalidad para desactivar las alarmas que se activen en el sitio de medición. A continuación se presentará el proceso de diseño previo y el desarrollo de las nuevas funcionalidades de conectividad.

# Justificación
La integración de un servidor embebido en el dispositivo se justifica por su capacidad de procesar datos localmente, reducir la dependencia de la conectividad externa y garantizar la continuidad del servicio en entornos críticos.

En primer lugar, el uso de un servidor embebido permite que los datos de los sensores escogidos durante la primera fase (acelerómetro, lluvaia, humedad del suelo, vibración) se analicen directamente en el dispositivo, generando alertas inmediatas sin necesidad de depender de la nube. Este enfoque de “edge computing” reduce la latencia y hace que los sistemas de alerta sean más confiables, especialmente en zonas rurales con conectividad inestable [2].

Otra ventaja clave es la resiliencia ante fallos de red. Como evidencia el estudio "Landslide Monitoring and Early Warning System based on Edge Computing" la operación local del sistema con servidores intermedios permite mantener el registro de datos y la activación de alertas, incluso cuando la red móvil presenta interrupciones temporales [2].

Finalmente, estudios recientes resaltan que los sistemas IoT aplicados a deslizamientos no solo deben ser tecnológicamente eficientes, sino también autónomos y de bajo costo, para poder implementarse en comunidades vulnerables donde la infraestructura es limitada. El procesamiento local mediante servidores embebidos es, por tanto, una solución práctica que fortalece la efectividad de los sistemas de alerta temprana y aporta directamente a la reducción de riesgos de desastre [3].

# Diseño previo del dispositivo IoT
Durante la fase previa del challenge se creó un dispositivo IoT con el objetivo de captar diferentes variables del ambiente como la humedad del suelo, la lluvia, la inclinación del suelo y las vibraciones mediante sensores como el Raindrop Detector [4], MPU6050 (acelerómetro) [5] , FC-28 (humedad del suelo) [6] y el SW-420 (vibración) [7]. A partir de los datos captados mediante estos sensores se implementó una lógica de fusión que compara y combina las variables para determinar el nivel de alerta que se va a emitir. Todas las alertas de esta primera fase eran "in situ", es decir, en el lugar de la medida. En este caso se implementaron alertas de color mediante luces LED (roja, amarilla y verde, dependiendo de el nivel de alerta) y un buzzer para complementar la alerta visual.

## Lógica de fusión de las alertas



# Referencias
[1] “ESP32 Web Server - Arduino IDE | Random Nerd Tutorials,” Jul. 16, 2018. https://randomnerdtutorials.com/esp32-web-server-arduino-ide/

‌[2] S. Hao, W. Hao, J. Fu, F. Jiang, y Q. Zhang, “Landslide Monitoring and Early Warning System based on Edge Computing,” IOP Conf. Ser.: Earth Environ. Sci., vol. 861, no. 4, Art. no. 042056, 2021, doi: 10.1088/1755-1315/861/4/042056.

[3] S. Bagwari, A. Gehlot, R. Singh, N. Priyadarshi, and B. Khan, “Low-Cost Sensor-Based and LoRaWAN Opportunities for Landslide Monitoring Systems on IoT Platform: A Review,” IEEE Access, vol. 10, pp. 7107–7127, 2022, doi: https://doi.org/10.1109/access.2021.3137841.

[4] “Guide for Rain Sensor FC-37 or YL-83 with Arduino | Random Nerd Tutorials,” Jul. 14, 2016. https://randomnerdtutorials.com/guide-for-rain-sensor-fc-37-or-yl-83-with-arduino/

[5] “Tutorial MPU6050, Acelerómetro y Giroscopio,” Naylamp Mechatronics - Perú. https://naylampmechatronics.com/blog/45_tutorial-mpu6050-acelerometro-y-giroscopio.html

[6] Play with Circuit, “Interfacing Soil Moisture Sensor With Arduino,” Medium, Jul. 24, 2024. https://medium.com/@playwithcircuit/interfacing-soil-moisture-sensor-with-arduino-be0e491b1a05 (accessed Sep. 22, 2025).
‌
[7] “Lección 24: Módulo Sensor de Vibración (SW-420) — documentación de SunFounder Universal Maker Sensor Kit -,” Sunfounder.com, 2025. https://docs.sunfounder.com/projects/umsk/es/latest/03_esp32/esp32_lesson24_vibration_sensor.html#esp32-lesson24-vibration-sensor (accessed Sep. 22, 2025).
‌
‌
‌