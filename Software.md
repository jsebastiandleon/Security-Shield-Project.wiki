## Módulo 1 (GSM)

### Configuración del sim800l.

```py

gsm = machine.UART(2, 115200)
```

### Funciones del GSM.

A través de comandos AT es posible configurar el número al que se desea enviar el mensaje y el mensaje que se le desea enviar a dicho número.

```py

def sim800l():
    gsm.write('AT+CMGF=1\r')
    utime.sleep(2)
    gsm.write('AT+CMGS="+123"\rLlamando a emergencias\r')
    utime.sleep(2)
    gsm.write('\x1A')
    gsm.read()
    gsm.read()
    bot.send_message(chat_id=id, text='Llamando a emergencias')

```

## Módulo 2 (Detección de Anomalías)

En este caso se programó un código que permitiera avisarle al usuario cuando los niveles de metano o de humo eran peligrosos. Para esto se construyó la siguiente tabla [1] [2]:

| Nivel de Seguridad | Metano (ppm) | Humo (ppm) | Tiempo de Exposición Máximo |
| ------------- | ------------- | ------------- | ------------- |
| Seguro  | <5300  | <550 | NA |
| Bajo  | 5300 - 10000  | 550 - 600 | 8 horas |
| Medio | 10000 - 50000 | 600 - 800 | 1 hora |
| Alto | 50000 - 150000 | 800 - 1000 | 30 minutos |
| Peligroso | >150000 | >1000 | 15 minutos |

Con esto entonces se le enviaba una alerta al usuario en caso de que se llegara a un nivel riesgoso, dándole algunas recomendaciones para llevar a cabo. Un ejemplo de esto es cuando el nivel de metano es de 10000 (Alto), el sistema le envía los siguientes mensajes:

`"Niveles nocivos de gas para una exposición de hasta 30 min"`

`"Se recomienda actuar rápido para reducir la fuga"`

`"No prender un encendedor, luces, y evitar conectar y/o utilizar electrodomésticos"`

Así mismo, se construyó una parte de código que permitiera indicar los datos de las mediciones del sensor cuando el usuario las pidiera.

## Módulo 3 (Detección de Movimiento No Deseado)

## Módulo 4 (Monitoreo Puertas y/o Ventanas)

### Configuración del reed switch.

```py

reed = Pin(19, Pin.IN, Pin.PULL_UP)
```
Se toma el GPIO 19 de la ESP32 y se configura como una entrada tipo PULL_UP.

### Funciones del sensor.

Configuración básica para que funcione como cualquier interruptor.

```py

def reed_lecture():
    if reed.value():
        bot.send_message(chat_id=id, text='La puerta esta abierta')
    else:
        bot.send_message(chat_id=id, text='La puerta esta cerrada')

```
A través de la anterior función se está monitorendo constantemente el estado del interruptor (GPIO19), pues cuando se le acerca un imán al reed switch  este se cierra y conecta el GPIO19 a tierra dando como resultado un 0. Una vez que se retira el imán el reed switch se abre y, debido a que el GPIO19 se configuro como PULL_UP, entonces se tiene un 1 en el mismo.

Por medio de la librería de Telegram es posible enviar mensajes al usuario a través de un bot, para que este pueda conocer el estado de la puerta cuando lo desee.

```py

@bot.add_message_handler('^puerta|Puerta|PUERTA$')
def puerta(update):
    reed_lecture()

```

En caso de que la puerta se abra es posible notificarle al usuario por medio de una alerta en Telegram representada por la siguiente función.

```py

def reed_alert():
    if reed.value():
        bot.send_message(chat_id=id, text='La puerta esta abierta') 

```



## Telegram

### Crear el bot.

```py

from utelegram import Bot

TOKEN = 'Inserta el token de tu bot'

bot = Bot(TOKEN)

```

El TOKEN del bot es posible solicitarlo al momento de su creación a través del BotFather en la aplicación de Telegram.

### Añadir comandos para el bot.

Es posible crear una especie de funciones que son activadas a través de comandos insertados por el usuario en el chat del bot (los comandos deben empezar con '/' ).

Un ejemplo se ve a continuación:

```py

@bot.add_command_handler('Saludar')
def start(update):
    update.reply('Hola')

```
En el anterior ejemplo al escribir en el chat del bot '/Saludar' recibiremos como respuesta por parte del bot un mensaje con un 'Hola'.

 
### Hacer que el bot responda a ciertos mensajes.

Es posible crear una especie de funciones que se activan al escribir ciertos mensajes en el chat del bot sin necesidad de usar el formato para comandos descrito previamente. Un ejemplo en el siguiente código muestra como al escribir las palabras 'Perro y Gato' el bot responde con 'Son mascotas'.

```py

@bot.add_message_handler('^Perro|Gato$')
def hello(update):
    update.reply('Son mascotas')

```

### Enviar mensajes.

Otra forma de enviar mensajes es a través de la siguiente función:

```py

bot.send_message(chat_id=id, text='Mensaje que desee enviar')

```

Con esta función es posible hacer que el bot envie un mensaje sin necesidad de haber recibido un comando previamente, solo es necesario ingresar como parámetros el ID del chat y el mensaje que desee que el bot envie.


### Inicializar el Bot.

```py

bot.start_loop()

```

En caso que desees ejecutar otras funciones en segundo plano o en paralelo al bot es posible hacerlo de la siguiente forma:

```py

def main():
    while True:
        print('hola')
	
bot.start_loop(main, (,))

```





## Referencias

[1] S. Sheridan, L. Kalkstein, A. Kalkstein, S. Greene, "Methane and Natural Gas Exposure Limits", Epidemiology, 2011. Disponible en: https://journals.lww.com/epidem/Fulltext/2011/01001/Methane_and_Natural_Gas_Exposure_Limits.771.aspx

[2] J. Berenguer, F. Bernal, "NTP 549: El dióxido de carbono en la evaluación de la calidad del aire interior", Centro Nacional de Condiciones de Trabajo, Ministerio de Trabajo y Asuntos Sociales de España, 2000. Disponible en: https://www.insst.es/documents/94886/327064/ntp_549.pdf/e9364a82-6f1b-4590-90e0-1d08b22e1074