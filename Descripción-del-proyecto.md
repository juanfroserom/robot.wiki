# WAITER-BOT
> Juan Fernando Rosero,
> Jerson Andrés Mejía

![robot](https://scontent.fbog2-2.fna.fbcdn.net/v/t34.0-12/26940385_10155544445436032_106792341_n.png?oh=c0038b72a4432daae336946bcd4a8083&oe=5A6C93A6)

## DESCRIPCIÓN
El Waiter-Bot es un vehículo diseñado para entregar los pedidos dentro de un restaurante con el fin de agilizar y optimizar el proceso. El robot es capaz de evitar los obstáculos que se presenten en la ruta establecida hasta determinada mesa de modo que la entrega del pedido se realice de forma ágil y eficiente.
Para el desarrollo e implementación del robot se utilizó una tarjeta Onion Omega 2+, la cual está conectada a una placa que cuenta con un oscilador de 12MHz, y un microcontrolador STM32, que está basado en el procesador ARM ® Cortex®-M, combinando un alto rendimiento, capacidades en tiempo real, procesamiento de señales digitales, y bajo consumo de energía, operación de baja tensión, todo esto manteniendo la plena integración y facilidad de desarrollo. Para esto se utiliza un sistema operativo en tiempo real ChibiOS capaz de realizar operaciones y procesar datos sin retrasos, optimizando los procesos. 

![bloques](https://scontent.fbog2-2.fna.fbcdn.net/v/t34.0-12/27292901_10155568372631032_1312750640_n.png?oh=534612bd079b84af4bcfead598ef6e81&oe=5A6CAF11)


Se cuenta con una distribución de 8 mesas ubicadas como se muestra en la siguiente figura, donde se tiene un eje X y un eje Y. El robot iniciará su recorrido en la posición (0,0) moviéndose en la dirección de X y Y para llegar a la mesa indicada. Al llegar a la mesa de destino, retornará a la posición inicial donde se le indicará la nueva mesa a la cual debe llevar un pedido. La distancia entre las mesas como se indica en la figura es de 59 cm. El espacio tendrá unas dimesiones de 8 unidades en X por 8 unidades en Y.

![mesas](https://scontent.fbog2-2.fna.fbcdn.net/v/t34.0-12/26943467_10155544438496032_1069098378_n.png?oh=e25c9096d171273c73d15bd9a46363a6&oe=5A6CD919)

El usuario podrá indicar las coordenadas en X y Y de destino mediante una aplicación web, desarrollada utilizando PHP, de modo que la Onion Omega 2+ entregue al STM32 la posición a la cual debe llegar el vehículo de acuerdo a los datos ingresados por el usuario. A continuación se muestra la interfaz de la aplicación donde se ingresarán las coordenadas.

![interfaz](https://scontent.fbog2-2.fna.fbcdn.net/v/t34.0-12/26942779_10155557525026032_428509122_n.png?oh=be2f990ba376c56106d7811d70b9e639&oe=5A6DBAA2)










