# WAITER-BOT
> Juan Fernando Rosero,
> Jerson Andrés Mejía

![FIGURA](https://scontent.fbog2-2.fna.fbcdn.net/v/t34.0-12/26940385_10155544445436032_106792341_n.png?oh=82b5cc83b0fbc7767c15be7fd0b99dd2&oe=5A674DA6)

## DESCRIPCIÓN
El Waiter-Bot es un vehículo diseñado para entregar los pedidos dentro de un restaurante con el fin de agilizar y optimizar el proceso. El robot es capaz de evitar los obstáculos que se presenten en la ruta establecida hasta determinada mesa de modo que la entrega del pedido se realice de forma ágil y eficiente.
Para el desarrollo e implementación del robot se utilizó una tarjeta Onion Omega 2+, la cual está conectada a una placa que cuenta con un oscilador de 12MHz, y un microcontrolador STM32, que está basado en el procesador ARM ® Cortex®-M, combinando un alto rendimiento, capacidades en tiempo real, procesamiento de señales digitales, y bajo consumo de energía, operación de baja tensión, todo esto manteniendo la plena integración y facilidad de desarrollo. Para esto se utiliza un sistema operativo en tiempo real ChibiOS capaz de realizar operaciones y procesar datos sin retrasos, optimizando los procesos. 

![puente h](https://scontent.fbog2-1.fna.fbcdn.net/v/t34.0-12/26941023_10155544822146032_2104749042_n.png?oh=b7f1e789d97b1985eb8185617bd4f3fc&oe=5A6090BE)


Se cuenta con una distribución de 8 mesas ubicadas como se muestra en la siguiente figura, donde se tiene un eje X y un eje Y. El robot iniciará su recorrido en la posición (0,0) moviéndose en la dirección de X y Y para llegar a la mesa indicada. Al llegar a la mesa de destino, retornará a la posición inicial donde se le indicará la nueva mesa a la cual debe llevar un pedido. La distancia entre las mesas como se indica en la figura es de 59 cm.

![FIGURA](https://scontent.fbog2-2.fna.fbcdn.net/v/t34.0-12/26943467_10155544438496032_1069098378_n.png?oh=357c0328afefd2e9c5a1c726392919e3&oe=5A679319)










