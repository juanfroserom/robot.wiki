## COMPONENTES Y FUNCIONAMIENTO

* Motoreductores DC
* Sensores B-D80NK
* Chip Onion Omega 2+
* Microcontrolador STM32
* Puente H L298N
* Estructura del robot y baterías
* Teclado matricial 4X4

### Puente H L298N
![puente h](https://i.ebayimg.com/images/g/jQwAAOSwYudXGQab/s-l300.jpg)

El puente H se alimenta con una batería de 9 voltios y tiene como entrada la señal PWM para cada motor. A él se conectan dos motores DC que giran de acuerdo a la velocidad establecida por la señal de PWM y tienen un sentido de giro definido a su vez por el mismo PWM. EL puente H cuenta con una salida lógica de voltaje de 5V, a través de la cual se alimenta el microcontrolador STM32.

### Motorreductor 
![Motorreductor](https://images-eu.ssl-images-amazon.com/images/I/412quYts+SL._AC_US218_.jpg)

Este motorreductor posee un voltaje de operación entre 3V y 12V, su velocidad varía dependiendo el estado de carga de la batería de alimentación del puente H y del ciclo útil del PWM recibido desde el microcontrolador, los motores se detienen cuando se encuentra un obstáculo o cuando el vehículo llega a su destino final, en caso de encontrar un obstáculo el PWM de uno de los motores aumenta para lograr hacer un giro de 90° y poder seguir moviéndose en línea recta, ya sea en dirección de X o Y.


### Sensor B-D80NK
![puente h](https://i.pinimg.com/236x/f5/44/d7/f544d779650ba00f757b0da6741ee6bf.jpg)

Se cuenta con dos sensores B-D80NK encargados de detectar los obstáculos ubicados en la trayectoria del robot. Cuenta con un emisor y un receptor infrarrojo, el sensor opera en un rango de 3 a 80 cm. Para el Waiter-bot se ajustó la distancia de detección en 17 cm con un ángulo de detección de 15 grados. Este sensor sólo cuenta con 3 pines, 2 para alimentación y el restante corresponde a un estado lógico, el cual se encuentra en estado alto cuando no se encuentra ningún obstáculo en el camino, y en estado bajo cuando encuentra algún obstáculo.

## Funcionamiento

Se cuenta con los variables PosFx y PosFy que representan la posición final a la cual debe llegar el vehículo. Estos datos se toman de la aplicación web en donde el usuario ingresa las coordenadas en X y Y a donde quiere que se dirija el robot.
El robot empieza su recorrido en el punto (0,0) y se mueve inicialmente a lo largo del eje X, hasta que llegue a la posición final en X o hasta que encuentre un obstáculo. 
En caso de llegar a la posición final en X, el robot realizará un giro de 90 grados a la izquierda y en caso de que no encuentre obstáculos avanzará hasta la posición final. 
En caso de encontrar un obstáculo el robot lo rodeará y continuará su recorrido en la dirección en la que se encontraba antes del obstáculo. En el siguiente diagrama de flujo se muestra la lógica con la que se mueve el robot donde PosCy y PosCx representan la posición del robot en los ejes X y Y.

La página en la cual el usuario ingresa las coordenadas de destino del robot se realizó utilizando PHP. Los datos son leidos mediante Python para posteriormente enviarse desde la Onion Omega 2+ hasta el Stm32 de modo que el Waiter-Bot se mueve hacia las coordenadas estipuladas, esquivando los obstáculos que se encuentren en el camino.

![puente h](https://scontent.fbog2-2.fna.fbcdn.net/v/t34.0-12/27294392_10155569480751032_839776947_n.png?oh=4133e268eb3a9ca8fd58fe82d9b1f7d6&oe=5A6E5F8F)

![diagrama](https://scontent.fbog2-2.fna.fbcdn.net/v/t34.0-12/26856901_10155544197736032_522832832_n.png?oh=3e4ddd57463886c31f36c143004acd65&oe=5A6C71E5)






