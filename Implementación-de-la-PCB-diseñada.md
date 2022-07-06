# Ubicación de componentes y ruteo

En esta etapa, se exportó el circuito esquemático diseñado y se asignó las respectivas huellas para lograr el proposito deseado. Así mismo, se utilizó una PCB doble cara, junto con componentes de montaje superficial (SMD) y _Through-hole_ accesibles comercialmente y los componentes de salida se ubicaron en los laterales de la caja con el fin de acceder a ellos fácilmente.

Luego, para determinar el ancho de las pistas de cobre, se utilizó la herramienta de KiCad de _Calculo de Placa/Ancho de Pista_, asumiento que por todos los caminos, excepto los que están conectados al regulador de 36V/5V, circulará máximo una corriente de 1 A, se obtuvo:

<p align="center">
  <img src="https://user-images.githubusercontent.com/86574571/177658582-5105c872-bf52-4c99-bd33-6668075050af.png" width="700" height="400" />
</p>

Y por los caminos que se encuentran conectados directamente a la batería de 36 V:

<p align="center">
  <img src="https://user-images.githubusercontent.com/86574571/177658412-7e2a5a8d-b60b-4f63-b7bd-b4a5d8516d8d.png" width="700" height="400" />
</p>

Finalmente, el ruteo de GND se hace a través de la creación de zonas de relleno en las caras frontal y trasera y el diseño final de la PCB se muestra a continuación:

<p align="center">
  <img src="https://user-images.githubusercontent.com/86574571/177656935-086e5262-6d42-49a7-aec1-010d5c24fb43.png" width="700" height="250" />
</p>

# Errores al elegir los componentes y huellas

En esta etapa, se presentaron varios errores que pueden ser corregidos en futuras implementaciones o simplemente los enunciamos para que no sucedan en proyectos futuros. Tuvimos errores al momento de escoger las huellas de los Socket donde van conectados los componentes de entrada dado que el tamaño de los sockets comerciales y en los cuales se realizan las pruebas de protoboard son de 2.5 mm, nosotros no nos fijamos en el tamaño y resultó más complicada la implementación física, ya que fue necesario utilizar cinta Ribbon para lograr conectar todos los componentes necesarios.

Así mismo, se implementaron resistencias y condensadores de _Through-hole_ pero, por optimización de espacio hubiera sido mejor implementar estos componentes de montaje superficial si se van a implementar de manera general y no hay restricciones que impidan su uso.

# Proceso de compa y fabricación