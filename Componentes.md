# ESP32-WROOM 32
En primer lugar, fue necesario seleccionar correctamente el módulo de la ESP32 a utilizar en el proyecto y los pines correspondientes al mismo. En este caso, se seleccionó el SoC EP32 con oscilador WROOM tal como se muestra a continuación: 

![image](https://user-images.githubusercontent.com/86574571/177595380-1ad2f4b1-7734-4903-9753-508d4bbe2892.png)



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


![Sensor_Current](https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/2f619c39740ec0856918f08e7d90388dd41f2a5d/Im%C3%A1genes/Sensor_Corriente.png =500x250)
