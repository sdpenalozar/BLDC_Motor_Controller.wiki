Para el diseño del esquemático se utilizó el software libre _KiCad_ dada la facilidad de manejo y posteriormente su sencilla conversión a placa de circuito impreso. Luego, teniendo ya definidos los componentes a utilizar, el circuito se dividió en las siguientes etapas:

# Consideraciones ESP32- WROOM 32 
En primer lugar, fue necesario seleccionar correctamente el módulo de la ESP32 a utilizar en el proyecto y los pines correspondientes al mismo. En este caso, se seleccionó el SoC EP32 con oscilador WROOM tal como se mencionó en la sección de componentes. Teniendo en cuenta esto, se utilizaron conectores globales para identificar las señales de los diferentes sensores que ingresan a a la ESP32, luego, a los pines que no son utilizados se utilizó el símbolo de no conexión para no presentar errores al momento de realizar el ruteo.


<p align="center">
  <img src="https://user-images.githubusercontent.com/86574571/177593829-075a5a81-013c-486f-b751-690907d40a52.png" width="550" height="600" />
</p>

# Circuito de operación ESP32 (Modo programación)

Dado que en la PCB a implementar solo se busca ubicar el chip de la ESP32-WROOM 32, entonces, resulta necesario agregar los pulsadores de _enable_ y _Boot_ conectados a tierra para ingresar al modo _reset_ o modo _boot/flash_, junto con sus respectivas resistencias de Pull-up en los pines de _EN_ e _IO0_ respectivamente tal como se muestra a continuación:


<p align="center">
  <img src="https://user-images.githubusercontent.com/86574571/177646397-ad6ce566-207d-4930-97ff-6dd654db230b.png" width="500" height="250" />
</p>


Luego, para subir los respectivos códigos, se utiliza el módulo USB TTL y se realiza la conexión de los pines TX y RX del módulo, a los pines RX0 y TX0 de la ESP32. Este módulo se puede conseguir fácilmente en [Mactronica](https://www.mactronica.com.co/conversor-mini-usb-a-ttl-ftdi-ft232rl) ó [Zamux Electronica](https://www.zamux.co/search?q=ttl) y toda la conexión correspondiente se muestra a continuación:  

<p align="center">
  <img src="https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/7f346c5d5b093c82c1eb75017593ac5a912d26ed/Im%C3%A1genes/Conexion_TTL.png" width="500" height="300" />
</p>

# 

# Reguladores de tensión

Además de lo mencionado anteriormente, fue necesario incluir al esquemático 2 reguladores de tensión dado que se utiliza una batería de 36V para alimentar todos los componentes, la ESP32 funciona óptimamente a 3.3V y algunos de los componentes del proyecto funcionan a 5 V. Entonces, se implementó un circuito que reduce la tensión de 36 V a 5 V mediante el regulador LM2576-S 5.0, el cual de acuerdo al datasheet y a lo recomendado por el fabricante, necesita un condensador a la entrada y a la salida, un diodo Shottky y una inductancia tal como se muestra en el diagrama inferior.
Por otra parte, también se introduce un regulador de 5 V a 3.3 V mediante el integrado ASM1117 para energizar la ESP32 y sensores como el de temperatura, donde se alimentaria en caso de ser necesario, el transceptor BUS CAN y el conector MicroSD. Este regulador requiere de un diodo de protección en serie con la entrada, un condensador a la entrada y dos condensadores a la salida de acuerdo al datasheet y recomendaciones del fabricante, así mismo, se emplea un diodo LED para verificar que se esté energizando completamente.

<p align="center">
  <img src="https://user-images.githubusercontent.com/86574571/177650726-2716f942-2c13-423f-bdde-ca6634577900.png" width="500" height="400" />
</p>

# Conectores y componentes

Finalmente, se emplean conectores tipo Socket y se verifica que los dispositivos de entrada y salida estén conectados correctamente a la ESP32. Así mismo, se contempla una futura ampliación de hardware, por lo que pese a que en este momento no se utilice, se implementan los circuitos correspondientes a los componentes de BUS CAN, MicroSD, I2C y un conector para un sensor de voltaje.

<p align="center">
  <img src="https://user-images.githubusercontent.com/86574571/177652765-82f7844e-f792-405f-94c9-9e269c2d2723.png" width="700" height="450" />
</p>




# Diseño completo del esquemático

Teniendo en cuenta lo anterior, el diseño completo del esquemático se muestra a continuación:

![image](https://user-images.githubusercontent.com/86574571/177591380-25e21714-e323-4785-91af-1d919b035a48.png)

Así mismo, para mayor detalle, se puede acceder al siguiente link: [Esquemático](https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/8a54a02ca0acd3ba4454d1fbfa399af5950db9e4/Proyecto%20KiCad/Esquematico_Completo.pdf)
