## Etapa de Potencia PCB

Con respecto a esta etapa se verificó el correcto funcionamiento de la placa visualizando el encendido del led que se implementó para verificar el correcto funcionamiento de esta etapa. Esta prueba se puede ver ilustrada en el siguiente [video](https://github.com/jsebastiandleon/Security-Shield-Project/blob/main/Fotos/Video%20Funcionamiento%20Etapa%20de%20Potencia%20PCB.mp4). Con esto entonces se procedió a medir el voltaje de alimentación de la ESP32, el cual fue de 3.3V, tal como se esperaba.

## Prueba de los Módulos con Telegram

El bot utilizado para realizar las pruebas se ilustra a continuación:

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/177827411-a5420198-353a-4277-9e7a-9718ff0aeab5.jpeg" width="400">

</p>

### Inicio

Para empezar a utilizar la plataforma de Telegram se debe empezar escribiendo el comando `/help`, con lo cual se despliega el menú principal:

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/177809468-67d0aca2-8893-4ea0-bd56-1cb61705ddf0.jpeg" width="400">
</p>

En este se pueden ver los diferentes comandos que se pueden utilizar, los cuales son `gas`, `cámara`, `puerta` y `123`.

### Módulo 1 (GSM)

Para probar el módulo GSM se procede a escribir el comando `123`:

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/177810343-5ac5391a-d40d-404a-b312-62748344693a.jpeg" width="400">
</p>

Con este se envió un SMS al usuario para avisarle que se llamará a emergencias debido a una anomalía preconfigurada en el código:

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/177836315-cc2625bb-5edd-465f-ab66-f64463a1e04a.jpeg" width="400">
</p>

### Módulo 2 (Detección de Anomalías)

Para probar el módulo del MQ2 se procede a escribir el comando `gas`:

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177820424-9de9ee36-51b6-407e-85d5-92ab1c910115.jpeg" width="400">
</p>


En este se puede observar las lecturas de metano y humo.

### Módulo 3 (Detección de Movimiento No Deseado)

Para probar el módulo del sensor PIR y la cámara se procede a escribir el comando `Cámara`:

<p align="center">
<img src="" width="400">
</p>

En este se puede observar que el sistema captura una foto del lugar y la envía a través del chat, pudiendo ver el usuario el estado de dicho lugar en tiempo real.

### Módulo 4 (Monitoreo Puertas y/o Ventanas)

Por último, para probar el módulo del reed switch se procede a escribir el comando `puerta`:

<p align="center">
<img src="https://user-images.githubusercontent.com/30605073/177820437-3af2a649-8681-4375-a68c-4466b32d5917.jpeg" width="400">
</p>

En este se puede observar que el sistema indica si la puerta está abierta o cerrada, según sea el caso.

## Referencias