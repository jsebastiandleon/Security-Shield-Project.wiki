## Alimentación.

Para la alimentación de todos los módulos se buscó poder alimentar a través de una batería portatil con el objetivo de poder darles autonomía energética a los mismos y no limitar su posicionamiento en base a la presencia de una toma de corriente a la cual conectarlos. Para cumplir esta tarea se uso el TP5400 como se ve a continuación:



### TP5400.

Es un módulo para carga y descarga de baterías con hasta 1A de corriente a la salida, en la anterior imagen es posible observar que está conectado a un puerto micro-usb tipo B el cual servirá para cargar la batería cuando esta se descarge. La corriente de salida es posible configurarla a través de R6 en donde para el proyecto por condiciones de temperatura en los componentes (cajas con poca ventilación) se decidió establecer una corriente de salida de 500mA a través de R6 con valor de 2K Ohm.

### Regulador de tensión AMS1117.

Es necesario colocar a la salida del módulo de carga de batería un regulador de tensión que disminuya la tensión de salida de 5v a una tensión de 3.3v esto debido a que la ESP32 solo puede operar a ese nivel de tensión y cualuiqer valor por encima o por debajo puede ocasionar daños o mal funcionamiento en la misma. Para dar solución a ese problema se usa un regulador de tensión AMS1117 el cual se le conectan capacitores que sirven como filtros para eliminar armónicos producto de la etapa enterior.

La salida de este regulador es de 3.3v y se conectan a la esp32 como se muestra a continuación:


## Módulo 1 (GSM)

## Módulo 2 (Detección de Anomalías)

## Módulo 3 (Detección de Movimiento No Deseado)

## Módulo 4 (Monitoreo Puertas y/o Ventanas)


## Referencias