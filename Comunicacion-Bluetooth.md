## Módulo Bluetooth
El dispositivo utilizado para la comunicación inalámbrica entre el microcontrolador y la Computadora fue el eb501-SER, ya que es capaz de tener comunicación vía Bluetooth con una tasa de baudios de 115200 y goza de puerto serial, además, es con el módulo del cual se disponía.



![](https://github.com/Robot-ICIVA/ICIVA-Project/blob/master/Comunicacion/eb501.png)

## Establecimiento de conexión con el Módulo Bluetooth

Para lograr el apareamiento con el módulo bluetooth utilizado, se siguió la lista de pasos establecida en el [Datasheet](https://github.com/Robot-ICIVA/ICIVA-Project/blob/master/Comunicacion/A7-UM-ebSerial.pdf) del dispositivo. A continuación, se mostrará un resumen de como establecer la conexión.

1. Antes de energizar el módulo, se mantiene presionado el botón de Reset del dispositivo, de tal forma que una vez este conectado, solo soltaremos el mismo cuando el LED 3 se haya apagado.
2. Desde el dispositivo con el cual se llevará a cabo la comunicación, se realizará la búsqueda del módulo para emparejar. La clave que trae éste por defecto es 0000.


## Modos de comunicación del módulo Bluetooth

* **Modo Diálogo**
Es el modo de operación que trae el dispositivo por defecto una vez es reiniciado. A través de éste se realiza la comunicación Bidireccional entre los dispositivos. Tal y como su nombre lo indica, establece un diálogo entre los dispositivos.

* **Modo Comando**
Es el modo sobre el cual se realizan las configuraciones según la preferencia del usuario. En este modo se puede Establecer tanto el nombre como la clave de seguridad del módulo wifi, entre otras opciones que se encuentran expresadas en el [Datasheet](https://github.com/Robot-ICIVA/ICIVA-Project/blob/master/Comunicacion/A7-UM-ebSerial.pdf). Para entrar en el modo comando desde el modo diálogo, basta con enviar la cadena de caracteres "+++" y se recibirá un "ACK" en señal de haber reconocido el comando. 

**El protocolo de comunicación** utilizado en este proyecto es explicado a detalle en este [LINK](https://github.com/Robot-ICIVA/ICIVA-Project/wiki/Protocolo-de-Comunicaci%C3%B3n-DemoQE-PC).