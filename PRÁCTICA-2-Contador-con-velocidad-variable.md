# DESCRIPCIÓN
Se implementó un sistema que decrementa un contador cada cierto tiempo. En dónde el tiempo puede ser modificado por el usuario mediante el uso de 2 push-buttons, en donde uno aumenta la velocidad y otro la disminuye. El resultado del contador es mostrado en un display de 7 segmentos y la velocidad se indica mediante 5 leds, que simbolizan la velocidad.
# OBJETIVO
El objetivo de esta práctica fue poner en práctica nuestros conocimientos en el manejo de un contador que va decrementando y como parte principal el familiarizarnos con el uso y programación de "delays" para generar retrasos en el programa.
# MATERIALES
1. Protoboard
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/protoboard.jpg)
2. PIC18F4550
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/PIC18.jpg)
3. 2 push buttom
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/push.jpg)
4. Display de 7 segmentos
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/display.jpg)
5. Resistencia de 1k
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/resistencia.jpg)
6. LEDS
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/leds.jpg)
# DESARROLLO
1. Lo primero que hicimos fue analizar el problema y enfocarnos en las velocidades ya que lo demás ya lo teníamos hecho por la practica pasada.
2. Declaramos al Puerto B como entrada y a los Puertos A y D como salida, el Puerto A va a los leds pues los utilizaremos para poder ver en que velocidad nos encontramos, y el Puerto D va al display donde se visualizara el contador. 
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/Saved%20Pictures/2.jpg)
3. Después se inicializaron las siguientes variables. 
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/Saved%20Pictures/3.jpg)
4. En esta parte realizamos todos los casos posibles del 1 al 9, en cada caso se movió el numero al acumulador así como se resto en la entrada. 
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/Saved%20Pictures/4.jpg)
5. En la siguiente parte se decrementa el contador en cualquier caso y se muestra el numero deseado en el display, igualmente el default en nuestro caso se muestra una "n".
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/5.jpeg)
6. En esta parte se toma la decisión así como se ve cada caso de las 5 velocidades diferentes.
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/6.jpeg) 
7. En esta parte se configuraron las 5 velocidades, como se ve en la imagen el primer delay (delay_1DS) nos ayudo bastante esta parte se realizo a base de prueba y error viendo los ciclos de cada instrucción.
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/7.jpeg)
8. Por último configuramos los leds para mostrar la velocidad en la que nos encontrábamos.
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/Saved%20Pictures/8.jpg)
9. En la siguiente imagen se ve la simulación realizada en Proteus para corroborar que nuestro programa hacia lo que le habíamos indicado, se puede observar los dos push buttoms, los 5 leds y el número 5 mostrado en el display.
![](https://github.com/A01733377/Practica2_LaboratorioMicrocontroladores/blob/master/Saved%20Pictures/9.jpg)
# PREGUNTAS Y RESULTADOS
1. ¿Generaste los retrasos de forma individual? ¿Qué harías si tuvieras que hacer 100 diferentes retrasos?
R= Para la práctica se generaron los retrasos de forma individual, esto tomando en relación el reloj del micro, además de tener en consideración que cada retraso es .1s, entonces tomando eso como referencia podemos decir que si queremos 100 diferentes retrasos entonces esto tardarían 10s en ejecutarse.
2.  Menciona algún otro problema presentado y la forma de solucionarlo
R= Otro problema estuvo relacionado a los LEDS, debido a que no podíamos hacer que se estuvieran prendiendo y apagando constantemente, eso lo solucionamos a través de una variable que nos permitió realizar esa acción de mandarlo a 1 y 0.
# VIDEO DEL PROTOTIPO
En el siguiente video se muestra la demostración de forma física: 
https://youtu.be/sp4AyS5bKCw