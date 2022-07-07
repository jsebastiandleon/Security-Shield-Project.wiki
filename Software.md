## Módulo 1 (GSM)

## Módulo 2 (Detección de Anomalías)

## Módulo 3 (Detección de Movimiento No Deseado)

## Módulo 4 (Monitoreo Puertas y/o Ventanas)

## Telegram

# Crear el bot.

```py

from utelegram import Bot

TOKEN = 'Inserta el token de tu bot'

bot = Bot(TOKEN)

```

El TOKEN del bot es posible solicitarlo al momento de su creación a través del BotFather en la aplicación de telegram.

# Añadir comandos para el bot.

Es posible crear una especie de funciones que son activadas a través de comandos insertados por el usuario en el chat del bot (los comandos deben empezar con '/' ).

Un ejemplo se ve a continuación:

```py

@bot.add_command_handler('Saludar')
def start(update):
    update.reply('Hola')

```
En el anterior ejemplo al escribir en el chat del bot '/Saludar' recibiremos como respuesta por parte del bot un mensaje con un 'Hola'.

 
# Hacer que el bot responda a ciertos mensajes.

Es posible crear una especie de funciones que se activan al escribir ciertos mensajes en el chat del bot sin necesidad de usar el formato para comandos descrito previamente. Un ejemplo en el siguiente código muestra como al escribir las palabras 'Perro y Gato' el bot responde con 'Son mascotas'.

```py

@bot.add_message_handler('^Perro|Gato$')
def hello(update):
    update.reply('Son mascotas')

```

# Enviar mensajes.

Otra forma de enviar mensajes es a través de la siguiente función:

```py

bot.send_message(chat_id=id, text='Mensaje que desee enviar')

```

Con esta función es posible hacer que el bot envie un mensaje sin necesidad de haber recibido un comando previamente, solo es necesario ingresar como parámetros el ID del chat y el mensaje que desee que el bot envie.


# Inicializar el Bot.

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