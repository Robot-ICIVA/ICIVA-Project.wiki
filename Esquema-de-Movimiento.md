![](https://github.com/Robot-ICIVA/ICIVA-Project/blob/master/Control/Trayectorias/i1.jpg)

En el esquema de movimiento empleado para el robot móvil, la trayectoria obtenida por el planificador de trayectorias (figura superior) es subdividida en puntos de control por el cual el robot debe transitar (puntos verdes mostrados en la figura inferior).

Es decir, cuando el robot llega a cierta distancia del punto de control (entre 4 y 6 cm), se considera que el robot ha llegado a este y se busca al siguiente punto de la trayectoria.

![](https://github.com/Robot-ICIVA/ICIVA-Project/blob/master/Control/Trayectorias/Trayectoria.png)

Para realizar el movimiento del robot a través de los puntos de control se optó por el eligir el esquema de movimiento holonómico (figura inferior) en el cual, una vez que se son obtenidas las coordenadas del robot, y conocido el punto de control al que se debe llegar, se reliza un primer movimiento de orientación, en el cual el vector de orientación del robot debe alinearse con el vector que va desde la posición del robot al punto de control.


![](https://github.com/Robot-ICIVA/ICIVA-Project/blob/master/Control/Imagenes/Ajuste%20de%20movimiento.png)

El vector de orientación del robot es calculado mediante la posición de los círculos presentes en la parte superior del robot. La posición del robot es el punto medio de las coordenadas del centro de los círculos que se encuentran en la parte superior del vehículo. Esto se puede apreciar en la figura inferior, donde se ha dibujado la posición del robot calculada sobre la imagen real y el vector de orientación, el cual parte de la posición calculada al centro del circulo delantero del robot.
 
![](https://github.com/Robot-ICIVA/ICIVA-qProject/blob/master/Control/Trayectorias/RealRobot.png)

Una vez el robot se ha alineado, el movimiento a seguir por el robot debe ser en linea recta para alcanzar al objetivo.