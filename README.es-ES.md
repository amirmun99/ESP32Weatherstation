

# ESP32Weatherstation
**Un proyecto de práctica de programación que utiliza un ESP32 + TFT ST7735 para mostrar información básica del tiempo obtenida de la API de OpenWeatherMap**

Descargo de responsabilidad: La totalidad de este código fue generado por GPT4, y la mayoría de este readme/guía fue generada por ChatGPT. Este proyecto fue una exploración personal sobre el uso de GPT para crear el código de mis proyectos personales, ya que carezco de habilidades de programación, pero tengo habilidades de diseño/fabricación. Por lo tanto, revisen ustedes mismos el código y la guía de instalación, ya que puede haber imprecisiones.

Además, sí. La barra de progreso está codificada de forma estática para tardar 4 segundos, puramente por estética.

La carcasa fue diseñada en Fusion360 y no requiere ninguna herramienta para ensamblarse. La pantalla se encajará y quedará fija en su lugar; el ESP32 debe sujetarse con un pequeño trozo de cinta adhesiva de doble cara. La tapa también debe encajar a presión. Impresión mía en CF-PETG en una Bambu Labs P1S.

![IMG_3623](https://github.com/potatoworld/ESP32Weatherstation/assets/37276609/7d703d57-8970-4f28-890d-5677bccf6ad1)

# (GPT) Introducción y lista de componentes:

Este proyecto presenta una estación meteorológica impulsada por un ESP32, una herramienta práctica y educativa diseñada para entusiastas de la electrónica, la programación y el monitoreo meteorológico. Es un proyecto DIY de código abierto que proporciona actualizaciones meteorológicas en tiempo real obteniendo datos de la API de OpenWeatherMap. El objetivo principal de este proyecto es crear un dispositivo compacto, eficiente y fácil de usar que muestre información meteorológica de forma clara y precisa.

**Características**

Datos meteorológicos en tiempo real: Utiliza la API de OpenWeatherMap para mostrar las condiciones actuales del tiempo, la temperatura y los pronósticos de precipitación.
Microcontrolador ESP32: Aprovecha la potencia del ESP32 para la conectividad WiFi y el procesamiento robusto de datos.
Pantalla TFT: Incorpora una pantalla TFT Adafruit ST7735 para una presentación vívida y clara de los datos meteorológicos.
Interfaz de usuario: Cuenta con un diseño de pantalla simple e intuitivo con texto centrado y una barra de progreso de conexión WiFi.
Orientación en modo vertical (portrait): Optimiza el espacio de la pantalla y mejora la legibilidad.
Eficiencia energética: Diseñado con un enfoque en el bajo consumo de energía para un uso prolongado.
Personalizable: Abierto a modificaciones y personalizaciones tanto en aspectos de hardware como de software.


**Ideal para:**

Monitoreo meteorológico doméstico
Fines educativos en escuelas o talleres
Proyectos de aficionados para aprender IoT, programación de microcontroladores e integración de APIs
Entusiastas de la tecnología interesados en construir sus propias estaciones meteorológicas

**Lista de componentes electrónicos**

Placa de desarrollo ESP32: Actúa como el cerebro de la estación, proporcionando capacidades WiFi y procesamiento de datos.
Pantalla TFT Adafruit ST7735: Una pantalla compacta para mostrar datos meteorológicos.
Placa de ensayo (breadboard): Para prototipar y realizar conexiones sin soldadura.
Cables puente (jumper): Para conectar el ESP32 con la pantalla TFT.
Cable Micro USB: Para alimentar la placa ESP32.
Batería portátil opcional: Para hacer el dispositivo portátil.

**Configuración y uso**

Este proyecto requiere conocimientos básicos de ensamblaje electrónico y programación. El usuario debe configurar la placa ESP32, conectarla a la pantalla TFT y programarla utilizando el código de Arduino proporcionado. El código incluye funciones para conectar a WiFi, obtener datos de la API de OpenWeatherMap y mostrar la información en la pantalla. Los usuarios deben obtener su propia clave API de OpenWeatherMap e ingresar sus credenciales de WiFi para comenzar.

Este proyecto es una excelente manera de adentrarse en el mundo de IoT y los sistemas embebidos, proporcionando una experiencia práctica en la interconexión de hardware con APIs web y la creación de un gadget práctico para el uso diario*

**Contribución y colaboración**

Se agradecen las contribuciones al proyecto, ya sea que impliquen mejoras en el código, sugerencias para mejoras de hardware o actualizaciones de documentación. Este proyecto está destinado a ser una plataforma colaborativa y en evolución para el aprendizaje y la innovación en el campo de IoT y el monitoreo meteorológico.

# (GPT) Guía de instalación de software:

Esta guía le acompañará en la configuración de software requerida para el proyecto de la Estación Meteorológica con ESP32. Deberá instalar varias herramientas y bibliotecas de software, y luego cargar (grabar/flashear) el código proporcionado en su placa ESP32.

**Requisitos previos**

Conocimientos básicos de electrónica y programación.
Acceso a una computadora con conexión a internet.

**Paso 1:** Instalar Arduino IDE
El Entorno de Desarrollo Integrado (IDE) de Arduino se utiliza para escribir y cargar código en la placa ESP32.

Descargar Arduino IDE: Visite la página de Software de Arduino y descargue la versión adecuada para su sistema operativo (Windows/Mac/Linux).

Instalar Arduino IDE: Ejecute el instalador descargado y siga las instrucciones de instalación.

**Paso 2:** Instalar el soporte de la placa ESP32 en Arduino IDE

Después de instalar el Arduino IDE, debe agregar soporte para la placa ESP32.

Abra el Arduino IDE.
Vaya a File > Preferences.
En el campo "Additional Board Manager URLs", ingrese la siguiente URL:

https://dl.espressif.com/dl/package_esp32_index.json

Haga clic en "OK".

Vaya a Tools > Board > Boards Manager.

En el Administrador de Placas, busque "ESP32" e instale la última versión de "ESP32 by Espressif Systems".

**Paso 3:** Instalar las bibliotecas requeridas
Este proyecto requiere varias bibliotecas, incluidas las de la pantalla TFT y el análisis JSON.

Abra el Arduino IDE.

Vaya a Sketch > Include Library > Manage Libraries.

En el Administrador de Bibliotecas, busque e instale las siguientes bibliotecas:

*  Adafruit GFX Library 

* Adafruit ST7735 and ST7789 Library

* ArduinoJson

**Paso 4:**  Preparar el código

Descargar el código del proyecto: El código de la Estación Meteorológica ESP32 se encuentra en la página de GitHub del proyecto.

Extraiga el código descargado a una ubicación conocida en su computadora.

**Paso 5:** Configurar el código
Abra el Arduino IDE.

Abra el código descargado (File > Open y navegue a la ubicación del código).

Modifique el código para incluir sus credenciales de WiFi y su clave API de OpenWeatherMap.

**Paso 6:** Conectar el ESP32 a su computadora

Utilice un cable Micro USB para conectar la placa ESP32 a su computadora.

**Paso 7:** Cargar (flashear) el código en el ESP32

En el Arduino IDE, seleccione la placa y el puerto correctos:

Vaya a Tools > Board y seleccione "ESP32 Dev Module".

Vaya a Tools > Port y seleccione el puerto al que está conectado su ESP32.

Haga clic en el botón de carga (icono de flecha hacia la derecha) en el Arduino IDE para compilar y cargar el código en el ESP32.

**Paso 8:** Verificar el funcionamiento

Una vez que se haya cargado el código:

El ESP32 intentará conectarse a WiFi.

Al conectar exitosamente, obtendrá los datos meteorológicos y los mostrará en la pantalla TFT.


Resuelva cualquier problema verificando el monitor serial en el Arduino IDE (Tools > Serial Monitor).
Soporte y solución de problemas

Para obtener soporte adicional y resolver problemas, consulte el repositorio de GitHub del proyecto o los foros de la comunidad de Arduino.

Siguiendo estos pasos, su estación meteorológica con ESP32 debería estar operativa, proporcionando actualizaciones meteorológicas en tiempo real. ¡Disfrute su viaje hacia el mundo de IoT y la programación embebida!

# Configuración de pines (Pinout)

**Conexión de pines del ESP32 a la pantalla TFT Adafruit ST7735:**

VCC de la pantalla TFT (Alimentación) - Conectar a 3.3V del ESP32.

GND de la pantalla TFT (Tierra) - Conectar a GND del ESP32.

CS de la pantalla TFT (Selección de chip) - Conectar a GPIO 5 del ESP32 (según lo definido por #define TFT_CS 5).

RST de la pantalla TFT (Reinicio) - Conectar a GPIO 4 del ESP32 (según lo definido por #define TFT_RST 4).

DC de la pantalla TFT (Datos/Comando) - Conectar a GPIO 2 del ESP32 (según lo definido por #define TFT_DC 2).

MOSI de la pantalla TFT (Maestro a Esclavo) - Conectar a GPIO 23 del ESP32 (según lo definido por #define TFT_MOSI 23).

SCLK de la pantalla TFT (Reloj serial) - Conectar a GPIO 18 del ESP32 (según lo definido por #define TFT_SCLK 18).

BL de la pantalla TFT (Retroiluminación, si está disponible)
