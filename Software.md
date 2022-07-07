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

## Módulo 3 (Detección de Movimiento No Deseado)

## Módulo 4 (Monitoreo Puertas y/o Ventanas)

### Configuración del reed switch.

```py

reed = Pin(19, Pin.IN, Pin.PULL_UP)
   
```
Se toma el GPIO 19 de la ESP32 y se configura como una entrada y PULL_UP.

### Funciones del sensor.

Básicamente se configura para que funcione como cualquier interruptor.

```py

def reed_lecture():
    if reed.value():
        bot.send_message(chat_id=id, text='La puerta esta abierta')
    else:
        bot.send_message(chat_id=id, text='La puerta esta cerrada')

```
A través de la anterior función se está monitorendo constantemente el estado del interruptor (GPIO19), pues cuando se le acerca un imán al reed switch  este se cierra y conecta el GPIO19 a tierra dando como resultado un 0. Una vez que se retira el imán el reed switch se abre y debido a que el GPIO19 se configuro como PULL_UP entonces se tiene un 1 en el mismo.

Por medio de la librería de telegram es posible enviar mensajes al usuario a través del bot para que este pueda conocer el estado de la puerta cuando lo desee.

```py

@bot.add_message_handler('^puerta|Puerta|PUERTA$')
def puerta(update):
    reed_lecture()

```

En caso de que la puerta se abra es posible notificarle al usuario por medio de una alerta en telegram representada por la siguiente función.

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

El TOKEN del bot es posible solicitarlo al momento de su creación a través del BotFather en la aplicación de telegram.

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