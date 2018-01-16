# ROBOT MESERO

foto

## INTRODUCCIÓN
parla

## DESCRIPCIÓN
El xxxbot es un vehículo diseñado para entregar los pedidos dentro de un restaurante con el fin de agilizar y optimizar el proceso. El robot es capaz de evitar los obstáculos que se presenten en la ruta establecida hasta determinada mesa de modo que la entrega del pedido se realice de forma ágil y eficiente.

## COMPONENTES Y FUNCIONAMIENTO

* Motores DC
* Sensores B-D80NK
* Chip Onion Omega 2+
* Microcontrolador STM32
* Puente H L298N
* Estructura del robot y baterías
* Teclado matricial 4X4

### Puente H L298N
![puente h](https://i.ebayimg.com/images/g/jQwAAOSwYudXGQab/s-l300.jpg)

El puente H se alimenta con una batería de 9 voltios y tiene como entrada la señal PWM para cada motor. A él se conectan dos motores DC que giran de acuerdo a la velocidad establecida por la señal de PWM, esto a partir de la variación del ciclo útil de la señal PWM. 

### Sensor B-D80NK
![puente h](https://i.pinimg.com/236x/f5/44/d7/f544d779650ba00f757b0da6741ee6bf.jpg)

Se cuenta con dos sensores B-D80NK encargados de detectar los obstáculos ubicados en la trayectoria del robot. Cuenta con un emisor y un receptor infrarrojo, un tornillo que permite ajustar el rango de detección de 3 a 80 cm. Para el xxxbot se ajustó la distancia de detección en XX cm con un ángulo de detección de 15 grados.
En caso de encontrar un obstáculo, el sensor envía un bit 0 al microcontrolador y cuando no se encuentra ningún obstáculo en el camino, se envía un bit 1, indicando que el robot puede continuar con su trayectoria.

### Teclado matricial 4X4
![puente h](https://www.luisllamas.es/wp-content/uploads/2016/10/arduino-teclado-matricial-funcionamiento.png)

El teclado matricial se utiliza con el fin de determinar el número de mesa a la que debe ir el robot a entregar el pedido, por lo que se planteó un espacio con una distribución de 8 mesas a las cuales debe ir el vehículo. 
El teclado cuenta con 8 pines, los pines 1,2,3 y 4 representan las 4 filas del teclado mientras que los pines 5,6,7 y 8 representan las 4 columnas. Teniendo en cuenta que solo se necesitan los números del 1 al 8, no se usan la fila 4 y la columna 4, por lo que los pines 4 y 8 del teclado no se utilizan.




Se cuenta con una distribución de 8 mesas ubicadas como se muestra en la siguiente figura, donde se tiene un eje X y un eje Y. El robot iniciará su recorrido en la posición (0,0) moviéndose en la dirección de X y Y para llegar a la mesa indicada. Al llegar a la mesa de destino, retornará a la posición inicial donde se le indicará la nueva mesa a la cual debe llevar un pedido.

![FIGURA](https://scontent.fbog2-2.fna.fbcdn.net/v/t34.0-12/26857332_10155541997856032_766488502_n.png?oh=da835e6453f694c2aeb7ac3f864c5d59&oe=5A5F7B3D)








