Para el diseño del esquemático se utilizó el software libre _KiCad_ dada la facilidad de manejo y posteriormente su sencilla conversión a placa de circuito impreso. Luego, teniendo ya definidos los componentes a utilizar, el circuito se dividió en las siguientes etapas:

# Consideraciones ESP32- WROOM 32 
En primer lugar, fue necesario seleccionar correctamente el módulo de la ESP32 a utilizar en el proyecto y los pines correspondientes al mismo. En este caso, se seleccionó el SoC EP32 con oscilador WROOM tal como se mencionó en la sección de componentes. Teniendo en cuenta esto, se utilizaron conectores globales para identificar las señales de los diferentes sensores que ingresan a a la ESP32, luego, a los pines que no son utilizados se utilizó el símbolo de no conexión para no presentar errores al momento de realizar el ruteo.


<p align="center">
  <img src="https://user-images.githubusercontent.com/86574571/177593829-075a5a81-013c-486f-b751-690907d40a52.png" width="500" height="600" />
</p>




# Diseño completo del esquemático

![image](https://user-images.githubusercontent.com/86574571/177591380-25e21714-e323-4785-91af-1d919b035a48.png)
