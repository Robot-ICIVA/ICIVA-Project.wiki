[Protocolo Ultrasonido](#protocolo-de-comunicación-particular-para-el-sensor-ultrasonido)
## **Protocolo de comunicación DemoQE-PC:**

El protocolo de comunicación a implementar consta de una cabecera compuesta de 2 bytes, un byte de sinscronización (0xFF), y un byte que indica el tamaño del paquete.

Los bytes de data contenidos en el paquete siguen la convención de dejar el bit más significativo del byte en cero ("0A1A1A1A1A1A1A1”) ya que de esta forma el byte de sincronización es irrepetible en la trama.

En el caso de la comunicación desde la PC al Microcontrolador, se utiliza el paquete para enviar los comandos al micro.
Los comandos implementados son:
* set_PWM (0x01): Coloca el PWM de la rueda derecha e izquierda con las direcciones definidas en la trama
* com_camara(0x02) : Establece un puente entre el la PC y la camara a borde del ICIVA, donde el microcontrolador realiza el echo de lo que recibe.
* get_adc (0x03): El microcontrolador obtiene la medida del infrarrojo y la retorna a la PC. Debido a que la medicion del ADC es de 12 bits, los 5 bits más altos se envían en la forma “000A1A1A1A1A1" en el primer byte de data del paquete, y los restantes en 7 bits en la forma "0A1A1A1A1A1A1A1” se envían en el segundo byte de data.

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Protocolo%20de%20Comunicacion/Tabla_Protocolo_Com.jpg)