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

Creado y desarrollado por [Espressif Systems](https://www.digikey.com/es/supplier-centers/espressif-systems), ESP32, una serie de microcontroladores de bajo costo y de bajo consumo con sistema en chip con Wi-Fi y Bluetooth de modo dual integrados, es un avance para los ingenieros de automatización que no quieren verse envueltos en los matices de la radiofrecuencia (RF) y el diseño inalámbrico. Su bajo consumo de energía, sus múltiples entornos de desarrollo de código abierto y sus bibliotecas la hacen perfectamente adecuada para desarrolladores de todo tipo.

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177811640-7135a113-2a77-4d8e-ad25-aae08cef6e27.png" width="400">
</p>

Para nuestro proyecto se decidió poner una regleta a aquellos pines que no se fueran a utilizar, esto con el objetivo de no desperdiciar los pines y así poder usar la placa en otros proyectos futuros.


<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177814464-d6aa7dbe-16da-4817-bc43-fb0709e47672.png" width="200">
</p>

Para los botones de Boot y Enable se colocan resistencias de 10KOhm y en paralelo capacitores de 0.1uF para evitar malos funcionamientos producto del efecto rebote en los botones.


## Módulo 1 (GSM)

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177811701-2c71bd08-c2f5-4588-848e-3234c2af4f53.png" width="400">
</p>


## Módulo 2 (Detección de Gas y humo)

El MQ2 es un sensor muy sencillo de usar, ideal para medir concentraciones de gas GLP y GNV en el aire. Puede detectar concentraciones desde 300 hasta 10000 ppm. El módulo posee una salida analógica que proviene del divisor de voltaje que forma el sensor y una resistencia de carga. También tiene una salida digital que se calibra con un potenciómetro, esta salida tiene un Led indicador y la resistencia del sensor cambia de acuerdo a la concentración del gas en el aire.

El MQ-2 es sensible a GLP, i-butano, propano, metano, alcohol, hidrogeno y humo, para este módulo simplemente se conecta la alimentación, la tierra y el GPIO34 a la salida análoga del sensor MQ2 como se muestra a continuación.

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177815190-d8a3913b-b031-448a-a397-07e1bfb162b6.png" width="400">
</p>

Con respecto al diseño de PCB se emplea el mismo diseño para la alimentación solo que se le insertan cuatro pines para conectar el modulo.

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177815791-1cf3f860-ef43-4712-87aa-37cd6cbc9cb0.png" width="250">
</p>

El diseño en 3D de este módulo queda de la siguiente forma:

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177815805-d19b2eb2-aa6e-4998-b992-451d5ccf2568.png" width="250">
</p>





## Módulo 3 (Detección de Movimiento No Deseado)

## Módulo 4 (Monitoreo Puertas y/o Ventanas)

Un interruptor de lengüeta o reed switch o relé reed es un interruptor eléctrico activado por un campo magnético ya que cuando los contactos están normalmente abiertos se cierran en la presencia de un campo magnético. Este sensor se conecta al GPIO19 como se muestra a continuación:

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177811681-84753d5e-051e-46c2-b2c3-a51009f54e14.png" width="200">
</p>

Con respecto al diseño de PCB se emplea el mismo diseño para la alimentación solo que se le insertan el reed switch.

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177817387-3476806c-34d2-4bc0-8102-311c92f45354.png" width="250">
</p>

El diseño en 3D de este módulo queda de la siguiente forma:

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177817398-df4c8ef1-b590-4ee4-b16d-73846db60fc2.png" width="250">
</p>




## Referencias