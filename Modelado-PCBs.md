## Alimentación.

Para la alimentación de todos los módulos se buscó poder alimentar a través de una batería portatil con el objetivo de poder darles autonomía energética a los mismos y no limitar su posicionamiento en base a la presencia de una toma de corriente a la cual conectarlos. Para cumplir esta tarea se uso el TP5400.


### TP5400.

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177811573-2b7fc64b-4825-41af-ab7c-826551a803f0.png" width="400">
</p>


Es un módulo para carga y descarga de baterías con hasta 1A de corriente a la salida, en la anterior imagen es posible observar que está conectado a un puerto micro-usb tipo B el cual servirá para cargar la batería cuando esta se descarge. La corriente de salida es posible configurarla a través de R6 en donde para el proyecto por condiciones de temperatura en los componentes (cajas con poca ventilación) se decidió establecer una corriente de salida de 500mA a través de R6 con valor de 2K Ohm.

### Regulador de tensión AMS1117.

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177811607-85a2baef-3606-4b1a-b594-04636a99fe67.png" width="400">
</p>


Es necesario colocar a la salida del módulo de carga de batería un regulador de tensión que disminuya la tensión de salida de 5v a una tensión de 3.3v esto debido a que la ESP32 solo puede operar a ese nivel de tensión y cualuiqer valor por encima o por debajo puede ocasionar daños o mal funcionamiento en la misma. Para dar solución a ese problema se usa un regulador de tensión AMS1117 el cual se le conectan capacitores que sirven como filtros para eliminar armónicos producto de la etapa enterior.

## ESP32.

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177811640-7135a113-2a77-4d8e-ad25-aae08cef6e27.png" width="400">
</p>

## Módulo 1 (GSM)

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177811701-2c71bd08-c2f5-4588-848e-3234c2af4f53.png" width="400">
</p>


## Módulo 2 (Detección de Anomalías)

## Módulo 3 (Detección de Movimiento No Deseado)

## Módulo 4 (Monitoreo Puertas y/o Ventanas)

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177811681-84753d5e-051e-46c2-b2c3-a51009f54e14.png" width="200">
</p>


## Referencias