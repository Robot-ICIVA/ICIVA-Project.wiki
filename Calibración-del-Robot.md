En esta etapa, se busca obtener un modelo aproximado del movimiento real del robot.
![](https://github.com/Robot-ICIVA/ICIVA-Project/blob/master/Control/Imagenes/Coordenadas.png) 

Tomando en cuenta que el robot sel desplaza con una velocidad lineal v, y una rapidez angular w (figura superior), y que estas variables dependen de las velocidades  Vl y Vr de las ruedas derecha e izquierda, respectivamente,  mediante:

* Ecuación 1:
![](https://github.com/Robot-ICIVA/ICIVA-Project/blob/master/Control/Imagenes/ecuacion1.png)

* Ecuación 2:
![](https://github.com/Robot-ICIVA/ICIVA-Project/blob/master/Control/Imagenes/ecuacion3.png)

Como las velocidades de las ruedas depende del PWM aplicado a los motores DC, para tener un modela del robot se debe tener calibrada la relación PWM de entrada frente a la velocidad real de salida.

Para esto, se procedieron a realizar diferentes pruebas sobre el robot real (figura inferior), en las cuales se colocaba el PWM de las ruedas derecha e izquierda, en búsqueda de un movimiento en linea recta ( w = 0), lo que implica que las velocidades lineales en cada rueda deben ser iguales entre sí e iguales a la velocidad lineal del robot (ecuación 2).

![](https://github.com/Robot-ICIVA/ICIVA-Project/blob/master/Control/Imagenes/Calibracion.png)

