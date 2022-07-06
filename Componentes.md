# ESP32-WROOM 32
En primer lugar, fue necesario seleccionar correctamente el módulo de la ESP32 a utilizar en el proyecto y los pines correspondientes al mismo. En este caso, se seleccionó el SoC EP32 con oscilador WROOM tal como se muestra a continuación: 
![image](https://user-images.githubusercontent.com/86574571/177595380-1ad2f4b1-7734-4903-9753-508d4bbe2892.png)



Este módulo integra funciones de WiFi, Bluetooth que pueden ser usados en una amplia gama de aplicaciones, así mismo, permite el desarrollo de aplicaciones en diferentes lenguajes de programación, frameworks, librerías y recursos diversos. Para el presente proyecto se utilizará principalmente MicroPython y Arduino, sin embargo, también es posible elegir Esp-idf(Espressif IoT Development Framework) desarrollado por el fabricante del chip, RTOS's (como Zephyr Project, Mongoose OS, NuttX RTOS), Javascript (Espruino, Duktape, Mongoose JS), entre otros.

El datasheet del componente se puede observar más detalladamente en el siguiente [Datasheet ESP32- WROOM 32](Datasheets/ESP32-WROOM.pdf)



![image](https://user-images.githubusercontent.com/86574571/177593829-075a5a81-013c-486f-b751-690907d40a52.png)

# Sensor de corriente ACS712