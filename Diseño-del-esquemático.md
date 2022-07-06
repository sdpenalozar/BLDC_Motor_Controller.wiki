Para el diseño del esquemático se utilizó el software libre _KiCad_ dada la facilidad de manejo y posteriormente su sencilla conversión a placa de circuito impreso. Luego, teniendo ya definidos los componentes a utilizar, el circuito se dividió en las siguientes etapas:

# Consideraciones ESP32- WROOM 32 
En primer lugar, fue necesario seleccionar correctamente el módulo de la ESP32 a utilizar en el proyecto y los pines correspondientes al mismo. En este caso, se seleccionó el SoC EP32 con oscilador WROOM tal como se mencionó en la sección de componentes. Teniendo en cuenta esto, se utilizaron conectores globales para identificar las señales de los diferentes sensores que ingresan a a la ESP32, luego, a los pines que no son utilizados se utilizó el símbolo de no conexión para no presentar errores al momento de realizar el ruteo.


<p align="center">
  <img src="https://user-images.githubusercontent.com/86574571/177593829-075a5a81-013c-486f-b751-690907d40a52.png" width="550" height="600" />
</p>

# Circuito de operación ESP32 (Modo programación)

Dado que en la PCB a implementar solo se busca ubicar el chip de la ESP32-WROOM 32, entonces, resulta necesario agregar los pulsadores de _enable_ y _Boot_ conectados a tierra para ingresar al modo _reset_ o modo _boot/flash_, junto con sus respectivas resistencias de Pull-up en los pines de _EN_ e _IO0_ respectivamente tal como se muestra a continuación:


<p align="center">
  <img src="https://user-images.githubusercontent.com/86574571/177646397-ad6ce566-207d-4930-97ff-6dd654db230b.png" width="500" height="300" />
</p>


Luego, para subir los respectivos códigos, se utiliza el módulo USB TTL y se realiza la conexión de los pines TX y RX del módulo, a los pines RX0 y TX0 de la ESP32. Este módulo se puede conseguir fácilmente en [Mactronica](https://www.mactronica.com.co/conversor-mini-usb-a-ttl-ftdi-ft232rl) ó [Zamux Electronica](https://www.zamux.co/search?q=ttl) y toda la conexión correspondiente se muestra a continuación:  

<p align="center">
  <img src="https://github.com/sdpenalozar/BLDC_Motor_Controller/blob/7f346c5d5b093c82c1eb75017593ac5a912d26ed/Im%C3%A1genes/Conexion_TTL.png" width="500" height="300" />
</p>

# 

# Reguladores de tensión

Además de lo mencionado anteriormente, fue necesario incluir un regulador de voltaje de 3.3 V, puesto que la energía que se le suministrará externamente es mayor a este valor debido a los valores de tensión que las baterías convencionales del mercado suministran. Así pues, se presenta de la siguiente forma:

<p align="center">
  <img src="https://user-images.githubusercontent.com/86574571/177650726-2716f942-2c13-423f-bdde-ca6634577900.png" width="500" height="300" />
</p>




# Diseño completo del esquemático

Finalmente, el diseño completo del esquemático se muestra a continuación:

![image](https://user-images.githubusercontent.com/86574571/177591380-25e21714-e323-4785-91af-1d919b035a48.png)
