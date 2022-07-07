# ESP32-WROOM 32
En primer lugar, fue necesario seleccionar correctamente el módulo de la ESP32 a utilizar en el proyecto y los pines correspondientes al mismo. En este caso, se seleccionó el SoC EP32 con oscilador WROOM tal como se muestra a continuación: 

<p align="center">
  <img src="https://user-images.githubusercontent.com/86574571/177595380-1ad2f4b1-7734-4903-9753-508d4bbe2892.png" width="600" height="350" />
</p>

Este módulo integra funciones de WiFi, Bluetooth que pueden ser usados en una amplia gama de aplicaciones, así mismo, permite el desarrollo de aplicaciones en diferentes lenguajes de programación, frameworks, librerías y recursos diversos. Para el presente proyecto se utilizará principalmente MicroPython y Arduino, sin embargo, también es posible elegir Esp-idf(Espressif IoT Development Framework) desarrollado por el fabricante del chip, RTOS's (como Zephyr Project, Mongoose OS, NuttX RTOS), Javascript (Espruino, Duktape, Mongoose JS), entre otros.

Entre las principales características técnicas se encuentran:
* Voltaje de Alimentación: 3.3V DC (2.7~ 3.6V)
* Voltaje lógico entradas/salidas (GPIO): 3.3V
* Corriente de Operación: ~80mA (fuente superior a 500mA)
* SoC: ESP32 (ESP32-D0WDQ6)
* Frecuencia de Reloj: 240MHz
* SRAM: 520KB
* Memoria Flash Externa: 4MB
* Pines Digitales GPIO: 34 (incluyendo todos los periféricos)

El datasheet del componente se puede observar más detalladamente en el siguiente hipervínculo: [Datasheet ESP32- WROOM 32](https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/29bc2e563fb4cd56ed979f487b09f8ab0f6f8539/Datasheets/ESP32-WROOM.pdf)


# Sensor de corriente ACS712

En el presente proyecto, se utiliza el sensor de corriente ACS712 de capacidad 30 A. Este sensor se ubica a la salida de la batería de 36 V con el fin de medir la corriente que fluye mientras el motor se encuentra en movimiento y posteriormente la potencia, verificando de esta manera que no se sobrepasen los límites nominales específicos.

<p align="center">
  <img src="https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/2f619c39740ec0856918f08e7d90388dd41f2a5d/Im%C3%A1genes/Sensor_Corriente.png" width="250" height="200" />
</p>


El Sensor de Corriente ACS712 soporta mediciones de corriente de hasta 30 A en AC o DC. Internamente trabaja con un sensor de efecto Hall que detecta el campo magnético surgido de el paso de la corriente por un alambre de cobre interno y convirtiendo este campo en un voltaje variable. Esto significa que a mayor cantidad de corriente que tengamos, mayor voltaje se tiene en el pin. 
Entre las principales características técnicas se encuentran:

* Voltaje de Trabajo: 5V
* Rango Máximo:  (+/-) 30 A
* Salida análoga: 100mV/A
* Salida cuando no detecta corriente: 2.5 VCC
* Sensibilidad: 66 mV/A
* Resistencia interna: 1.2 mΩ

El datasheet del componente se puede observar más detalladamente en el siguiente hipervínculo: [Datasheet ACS712-30A](https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/2f619c39740ec0856918f08e7d90388dd41f2a5d/Datasheets/ACS712E-30A.pdf)

# Sensor de Temperatura DS18B20
El sensor DS18B20 permite medir temperaturas de hasta 125ºC y para el presente proyecto se utiliza en la presentación "sonda" con el fin de manipularlo y ubicarlo más fácilmente en la bateria del vehículo eléctrico. Dado que es un sensor digital, la señal leida no se degrada debido a la distancia del cableado. Puede funcionar en modo 1-Wire con una precisión de ±0.5°C con una resolución de 12 bits. También pueden utilizarse varios sensores sobre el mismo pin ya que internamente viene programado con un ID único de 64 bits para diferenciarlos. El rango de funcionamiento es de 3 a 5V por lo que se puede utilizar en practicamente cualquier sistema de que use microcontroladores.

<p align="center">
  <img src="https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/099ddc9665a70d739cf2fe7c06c79a4166a494de/Im%C3%A1genes/Sensor_Temperatura.png" width="400" height="300" />
</p>

Entre las principales características técnicas se encuentran:
* Rango de temperatura: -55 a 125°C
* Resolución: de 9 a 12 bits (configurable)
* Interfaz 1-Wire (Puede funcionar con un solo pin)
* Identificador interno único de 64 bits
* Multiples sensores puede compartir el mismo pin
* Precisión: ±0.5°C (de -10°C a +85°C)
* Tiempo de captura inferior a 750ms
* Alimentación: 3.0V a 5.5V

El datasheet del componente se puede observar más detalladamente en el siguiente hipervínculo: [Datasheet Sensor Ds18b20](https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/099ddc9665a70d739cf2fe7c06c79a4166a494de/Datasheets/DS18B20.pdf)


# Pantalla Nextion NX3224T028_011

Las pantallas táctiles LCD de Nextion son ideales para Arduinos o ESP32 porque la mayoría de sus funcionalidades y procesos son independientes en la pantalla. La comunicación con la ESP32 es a través de un puerto UART serie y tiene como ventaja que no utiliza muchos recursos o pines que se ocupan de una pantalla táctil de alta resolución, simplemente envía comandos serie a la pantalla o recibe notificaciones de eventos como pulsaciones de botones. En el presente proyecto esta pantalla se utiliza como interfaz de usuario para mostrar parámetros como corriente, tensión, estado de la batería, entre otros. Así mismo, mediante botón es posible establecer un cronómetro para controlar el tiempo durante las carreras. 

<p align="center">
  <img src="https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/f4f23d2d5eb556381c115557db7fb22f20fe6a32/Im%C3%A1genes/Nextion.png" width="400" height="300" />
</p>

Entre las principales características técnicas se encuentran:
* 320 x 240 Resolución
* RGB 65K colores true to life
* Interfaz de 4 pines fácil a cualquier anfitrión serial TTL.
* Memoria flash 4M para código de aplicación de usuario y datos.
* Consumo energético: 5 V65 mA.
* Alimentación de 3.3V

Así mismo, se utiliza el software [Nextion Editor](https://nextion.tech/nextion-editor/) para crear y diseñar las interfaces para la pantalla Nextion tal como se muestra a continuación:

<p align="center">
  <img src="https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/fe4aac76f82368fc41afcdb21cfd7b9b25bcaead/Im%C3%A1genes/Nextion_Editor.png" width="600" height="300" />
</p>

El datasheet del componente se puede observar más detalladamente en el siguiente hipervínculo: [Datasheet Pantalla Nextion](https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/17e106c58759a36505d1e95116afe55b8297ee66/Datasheets/Pantalla_NX3224T028.pdf)

# Controlador motor Brushless DC 

Finalmente, como último componente se tiene el controlador del motor Brushless DC del proyecto. Inicialmente se planteó diseñar este controlador para la Segunda Competencia Nacional de Vehículos Eléctricos, sin embargo, dado el tiempo limitado del proyecto y las dificultades que se nos presentaron durante el diseño, se decidió comprar la tarjeta que controla el motor y centrarnos en los aspectos de medición de corriente, potencia, temperatura y desarrollo de la interfaz gráfica con el usuario tal como se mencionaba anteriormente. Luego, se espera que para la competencia EcoShell Marathon se integren todos los componentes mencionados anteriormente y se tenga completamente diseñado el controlador.

<p align="center">
  <img src="https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/7f1ced7d89bdb6b8b3ff210311591e3ef048a0c2/Im%C3%A1genes/Controlador_Motor.png" width="400" height="400" />
</p>

Entre las principales características técnicas se encuentran:
* Voltaje de funcionamiento: DC 12V-36V
* Corriente de funcionamiento: <=15A
* Potencia del conductor: <=500W
* Voltaje de velocidad: 0.1V-5V
* Activar Control: Sí
* Protección contra sobrecorriente: Sí
* Control de dirección: Sí
* Señal de control de velocidad: Sí

El datasheet del componente se puede observar más detalladamente en el siguiente hipervínculo: [Datasheet Controlador motor Brushless DC](https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/17e106c58759a36505d1e95116afe55b8297ee66/Datasheets/Pantalla_NX3224T028.pdf)

