# Act31-LaPasarela

## CAMBIOS REALIZADOS:
He decidido cambiar valores del nodo Jugador, uno a uno, probando cada cambio individualmente.

## Primer intento (sin los cambios)
El intento consistió en correr hasta el borde para saltar y ahí soltar la flecha sin tocar nada mas, el cubo cruzó el hueco y llego hasta la meta solo sin tocar nada, debido a que con 110 de frenado la velocidad casi no baja

## Prueba - Primer cambio: Frenado 110 -> 600
El frenado es lo que tarda el cubo en pararse al soltar la flecha, lo cual me pareció lo mas importante en este juego por ello probé con 600 de frenado a ver si no llegaba a la meta ya que perdería todo el impulso al soltar la flecha. 
Haciendo el mismo recorrido con 600 el cubo para casi en seco al soltar la flecha por ello cae directamente al vacío esta vez.

## Prueba - Segundo cambio: Velocidad de salto 365 -> 500 y 365 -> 290
Se esperaba que con este cambio se llegara a la meta de un salto. con 600 de frenado cae en picado de todas formas, y con el frenado inicial tampoco llega a la meta de un salto sin tocar el suelo.
Por otro lado con 290 se esperaba que no llegara a saltarlo pero al contrario se saltaba perfectamente y se sentía mas justo.

## Prueba - Tercer cambio: Velocidad maxima de 280 -> 400
Se esperaba que fuera mas rapido y efectivamente llega mucho antes.

## Prueba - Cuarto cambio: Aceleración de 190 -> 600
Se esperaba que cogiera velocidad antes. Lo que paso efectivamente fue que alcanzo la velocidad máxima antes de llegar al salto por lo que llega antes.

## Prueba - Ultimo cambio: Gravedad de 950 -> 500
Se esperaba que caería mas despacio. Lo que sucedió fue que llega de un salto sin tocar el suelo.

## Versión final:
Los valores finales que he decidido implementar son 1000 de frenado, 800 de aceleración, velocidad máxima 320, gravedad 1000 y velocidad de salto 290. Los fui ajustando a medida que se probaban diferentes cosas ( el frenado subió de 600 a 1000 para eliminar el resbaleo al completo). 
Con el frenado a 1000 el cubo se para donde se suelta la flecha lo cual lo hace menos frustrante y mas controlable, ya que con 110 resbalaba tanto que llegaba a la meta aunque se soltaran las flechas, esto lo hace mas justo.
La aceleración a 800 hace que arranque casi al instante, con 190 había que esperar a que cogiera velocidad y daba una sensación muy lenta.
La gravedad la cambie a 1000 para evitar que el cubo flote, con 500 cruzaba el salto sin esfuerzo, con la nueva gravedad el salto es mas firme y hay que tener mas claro cuando saltar.
El salto lo reduje a 290 para así complementar a la gravedad y terminar de hacer el salto de la pasarela mas justo y razonable ya que antes con 365 de salto daba igual desde donde saltaras que casi siempre llegaba. 
Por ultimo la velocidad máxima a 320 hace que sea mas fácil de controlar, con 400 era demasiado rapido para una pasarela tan corta.

## Uso de IA
Use la IA para saber como organizar bien el README mediante títulos con ##
