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

Se cuenta con dos sensores B-D80NK encargados de detectar los obstáculos ubicados en la trayectoria del robot. Cuenta con un emisor y un receptor infrarrojo, El sensor opera en un rango de 3 a 80 cm, Para el xxxbot se ajustó la distancia de detección en 17 cm con un ángulo de detección de 15 grados. Este sensor sólo cuenta con 3 pines, 2 para alimentación y el restante corresponde a un estado lógico, el cual se encuentra en estado alto cuando no se encuentra ningún obstáculo en el camino, y en estado bajo cuando encuentra algún obstáculo.


### Teclado matricial 4X4
![puente h](https://www.luisllamas.es/wp-content/uploads/2016/10/arduino-teclado-matricial-funcionamiento.png)

El teclado matricial se utiliza con el fin de determinar el número de mesa a la que debe ir el robot a entregar el pedido, por lo que se planteó un espacio con una distribución de 8 mesas a las cuales debe ir el vehículo. 
El teclado cuenta con 8 pines, los pines 1,2,3 y 4 representan las 4 filas del teclado mientras que los pines 5,6,7 y 8 representan las 4 columnas. Teniendo en cuenta que solo se necesitan los números del 1 al 8, no se usan la fila 4 y la columna 4, por lo que los pines 4 y 8 del teclado no se utilizan.

Para leer la tecla que se presiona en el teclado se realiza un ciclo en el cual se asigna un estado bajo "0" a todos los pines del teclado. Posteriormente se asigna un estado alto "1" al primer pin de las filas (Pin 1) y se leen los pines de las columnas (5,6 y 7), de modo que el pin que tenga un estado alto mostrará la columna en la que se encuentra la tecla presionada, de modo que sabiendo la fila y la columna se conocerá el número presionado en el teclado. Este ciclo se repite para cada una de las filas para poder abarcar todo el teclado. 
En el siguiente diagrama se puede observar el proceso realizado para leer el número presionado por el usuario.

![puente h](https://scontent.fbog2-2.fna.fbcdn.net/v/t34.0-12/26913865_10155544515951032_1509219035_n.png?oh=c840b2d7cbc04b3860d1b07027f137f3&oe=5A687024)

## Funcionamiento

Se cuenta con una variable (Table) que representa internamente el número de la mesa a la cual debe dirigirse el robot, de modo que cuando el usuario oprime un número en el teclado matricial el robot conoce la posición final en X (PosFx) y la posición final en Y (PosFy) a donde debe dirigirse. 
El robot empieza su recorrido en el punto (0,0) y se mueve inicialmente a lo largo del eje X, hasta que llegue a la posición final en X o hasta que encuentre un obstáculo. 
En caso de llegar a la posición final en X, el robot realizará un giro de 90 grados a la izquierda y en caso de que no encuentre obstáculos avanzará hasta la posición final. 
En caso de encontrar un obstáculo el robot lo rodeará y continuará su recorrido en la dirección en la que se encontraba antes del obstáculo. En el siguiente diagrama de flujo se muestra la lógica con la que se mueve el robot donde PosCy y PosCx representan la posición del robot en los ejes X y Y.

![puente h](https://scontent.fbog2-2.fna.fbcdn.net/v/t34.0-12/27043418_10155544846901032_1333676649_n.png?oh=6f97a36fa7ec321267d42a00315dc135&oe=5A676EE0)

![puente h](https://scontent.fbog2-2.fna.fbcdn.net/v/t34.0-12/26856901_10155544197736032_522832832_n.png?oh=c40fd1d7e95a727de4eff95fab708b1f&oe=5A672BE5)




