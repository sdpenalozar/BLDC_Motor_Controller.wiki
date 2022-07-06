Para el diseño del esquemático se utilizó el software libre _KiCad_ dada la facilidad de manejo y posteriormente su sencilla conversión a placa de circuito impreso. Teniendo en cuenta esto, el circuito se dividió en las etapas que se muestran a continuación:

# Consideraciones ESP32- WROOM 32 
En primer lugar, fue necesario seleccionar correctamente el módulo de la ESP32 a utilizar en el proyecto y los pines correspondientes al mismo. En este caso, se seleccionó el SoC EP32 con oscilador WROOM tal como se muestra a continuación: 
![image](https://user-images.githubusercontent.com/86574571/177595380-1ad2f4b1-7734-4903-9753-508d4bbe2892.png)



![image](https://user-images.githubusercontent.com/86574571/177593829-075a5a81-013c-486f-b751-690907d40a52.png)

Teniendo en cuenta esto, se utilizaron conectores globales para identificar las señales de los diferentes sensores que ingresan a a la ESP32, luego, a los pines que no son utilizados se utilizó el símbolo de no conexión para no presentar errores al momento de realizar el ruteo.


# Diseño completo del esquemático

![image](https://user-images.githubusercontent.com/86574571/177591380-25e21714-e323-4785-91af-1d919b035a48.png)
