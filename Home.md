Proyecto I – Dots 
Instituto Tecnológico de Costa Rica 
Área de Ingeniería en Computadores 
Algoritmos y Estructuras de Datos I (CE 1103) 
Segundo Semestre 2018
Valor 25%
Estudiantes:
Stephanie Abigail Abarca Brenes.   
Keyner Gómez Pana.
Viviana Villalobos Valverde.
  
  
## Descripción del problema
Se desea implementar el juego multiplayer dots en el lenguaje de programación Java. Este va a contar con un servidor que será el que maneje la lógica del juego y con un cliente que le mostrará la información al usuario. Para esta implementación el juego soportará cualquier tipo de polígono, de cualquier tamaño que quepa en el tablero el cual será una matriz echa con una lista de listas enlazadas. Además, cada vez que algún jugador termine de hacer una figura se debe colorear su área e inhabilitar los puntos que estén dentro de esta. La comunicación entre el cliente y el servidor se hará por medio de JSON.







## **Planificación y administración del proyecto**
### Historias de usuario (SE: Servidor, CL: ClientApp, CU: Caso de Uso) 

*       CU-CL1: Ver los puntos en la pantalla.
*  	CU-CL2: Hacer Líneas.
*  	CU-CL3: Hacer figuras. 
*  	CU-SE1: Esperar a que el contrincante juegue.
* 	CU-SE2: Aumentar el puntaje.
*  	CU-SE3: Enviar la información al otro jugador. 
*  	CU-SE4: Juego terminado.
*  	CU-CL4: Rellenar las figuras con color. 
*  	CU-SE5: Inhabilitar la sección de figuras rellenas.
*  	CU-SE6: Iniciar juego.
*  	CU-SE7: Cambiar de turno.

## Distribución de historias de usuario por criticalidad y secuencia de uso 
`<table> 
<tr> <td>Prioridad </td> <td>Criticalidad</td> <td>Secuencia de uso  </td> </tr>
<tr> <td>1</td> <td>CU-CL1</td> <td>CU-CL1 </td> </tr>
<tr> <td>2</td> <td>CU-CL2</td> <td>CU-CL2 </td> </tr>
<tr> <td>3</td> <td>CU-SE6</td> <td>CU-SE3 </td> </tr>
<tr> <td>4</td> <td>CU-SE3</td> <td>CU-SE7 </td> </tr>
<tr> <td>5</td> <td>CU-SE1</td> <td>CU-SE1 </td> </tr>
<tr> <td>6</td> <td>CU-SE7</td> <td>CU-CL3 </td> </tr>
<tr> <td>7</td> <td>CU-CL3</td> <td>CU-CL4 </td> </tr>
<tr> <td>8</td> <td>CU-CL4</td> <td>CU-SE5 </td> </tr>
<tr> <td>9</td> <td>CU-SE2</td> <td>CU-SE2 </td> </tr>
<tr> <td>10</td> <td>CU-SE5</td> <td>CU-SE6 </td> </tr>
<tr> <td>11</td> <td>CU-SE4</td> <td>CU-SE4 </td> </tr>
</table>`

## Plan de iteraciones.
1. El usuario solicita iniciar una partida. (CU-SE7)
1. La aplicación cliente le muestra al usuario la interfaz. (CU-CL1)
1. El usuario dibuja sus primeras líneas(CU-CL2)
1. Se envía la información al otro usuario(CU-SE3)
1. Se cambia de turno. (CU-SE8)
1. Se recibe información del otro usuario. (CU-SE6) 
1. El usuario forma figuras(CU-CL3)
1. El servidor inhabilita el área de la figura formada(CU-SE5)
1. El servidor rellena de color el área de la figura. (CU-CL4)
1. El servidor aumenta el puntaje del jugador(CU-SE2)
1. Se envía la información al otro usuario(CU-SE3)
1. Se cambia de turno. (CU-SE8)
1. Se recibe información del otro usuario. (CU-SE6) 
1. Cuando se acaba el espacio de la matriz se termina el juego(CU-SE4)

## Asignación de user stories 

`<table>
<tr> <td>Abigail</td> <td>Keyner</td> <td>Viviana</td> </tr>
<tr> <td>CU-CL2</td> <td>CU-SE1</td> <td>CU-CL1 </td> </tr>
<tr> <td>CU-CL3</td> <td>CU-SE3</td> <td>CU-CL4 </td> </tr>
<tr> <td>CU-SE2</td> <td>CU-SE4</td> <td>CU-SE5</td> </tr>
<tr> <td></td> <td>CU-SE7</td> <td>CU-SE6 </td> </tr>
</table>`

## Descomposición de cada historia de usuario.

![](https://github.com/cookiesvillalobos/Dots/blob/master/User%20Stories/Cu-CL1.png)

![](https://github.com/cookiesvillalobos/Dots/blob/master/User%20Stories/CU-CL2.png)

![](https://github.com/cookiesvillalobos/Dots/blob/master/User%20Stories/CU-CL3.png)

![](https://github.com/cookiesvillalobos/Dots/blob/master/User%20Stories/CU-CL4..png)

![](https://github.com/cookiesvillalobos/Dots/blob/master/User%20Stories/CU-SE1.png)

![](https://github.com/cookiesvillalobos/Dots/blob/master/User%20Stories/CU-SE2.png)

![](https://github.com/cookiesvillalobos/Dots/blob/master/User%20Stories/CU-SE3.png)

![](https://github.com/cookiesvillalobos/Dots/blob/master/User%20Stories/CU-SE4.png)

![](https://github.com/cookiesvillalobos/Dots/blob/master/User%20Stories/CU-SE5.png)

![](https://github.com/cookiesvillalobos/Dots/blob/master/User%20Stories/CU-SE6.png)

![](https://github.com/cookiesvillalobos/Dots/blob/master/User%20Stories/CU-SE7.png)


Diagrama de clase**
![UML](https://github.com/cookiesvillalobos/Dots/blob/master/UML.jpg)


**Descripción de las estructuras de datos desarrolladas**
Se desarrolló una Lista Enlazada, de tal forma que pueda soportar todos los tipos de datos y que cada lista que se haga sólo pueda contener un tipo de dato. 

![](https://github.com/cookiesvillalobos/Dots/blob/master/Lista%20Enlazada.PNG)

La imagen hace referencia a como se ven las listas enlazadas, una vez que se les va añadiendo nodos. La lista es un conjunto de nodos que cada uno tiene un enlace al siguiente, excepto el último que no apunta a nada. Las listas tienen métodos como insertar datos al inicio de la lista, ver cierto dato en un índice específico. 
Así a estas listas se les pueden eliminar datos, obtener el tamaño de la misma u obtener todos los datos pertenecientes a dicha lista.

Así mismo se desarrolló la matriz a utilizar para hacer los puntos en la pantalla. La matriz es de 9*9, en cada posición, dentro de las listas, de índice par hay un 0 y en las de índice impar hay un 1. Cuando está se recorre para dibujarla cada vez que hay un 1 dibuja un punto y los ceros son para tener espacios entre los puntos dibujados.


**Descripción detallada de los algoritmos desarrollados**
* Líneas:
Para determinar si una línea se puede o no, realizar. Se envían las coordenadas, de los puntos dentro de la matriz, a un método. Esta se encarga de determinar si estos puntos son adyacentes o están separados. Para determinar si son adyacentes los compara: si ambas "X" son iguales entonces revisa si las "Y" son diferentes por una unidad, si las "X" son distintas entonces revisa si las "Y" son iguales y si las "X" difieren en una unidad. Si alguno de estos casos de cumple, se permite hacer la línea, si no entonces deberá seleccionar otros puntos.

* Figuras:
Para determinar si un cuadrado está hecho o no. Se realizó un algoritmo, donde cada línea está guardada dentro de una lista. Son dos listas, una para las líneas verticales y otra para las líneas horizontales. Ya las líneas existen y cada una de ellas tiene un atributo de si están hechas o no. Si están hechas se dibuja en la pantalla. 
![](https://github.com/cookiesvillalobos/Dots/blob/master/Cuadros.PNG)

Cada cuadrado que sea probable formar tiene un número asignado y según donde están colocados les corresponde cada línea. Cada conjunto de cuadrados está relacionado a un algoritmo de determinación según su posición en la tabla.Para determinar cuales líneas deben de estar dibujadas se revisan las listas buscando las líneas establecidas entonces:
- Para los cuadrados del 0 al 7, las líneas verticales están definidas por (c*4) y (c*4)+1; en las horizontales sería (c*3) y (c*3)+3. Siendo c, en ambas el número del cuadrado.
- Para los cuadrados del 8 al 15, las líneas verticales están definidas por (c-8)*4+1 y (c-8)*4+2; en las horizontales sería (c-8)*3+1 y (c-8)*3+4. Siendo c, en ambas el número del cuadrado.
- Para los cuadrados del 16 al 23, las líneas verticales están definidas por (c-16)*4+2 y (c-16)*4+3; en las horizontales sería (c-16)*3+2 y (c-16)*3+5. Siendo c, en ambas el número del cuadrado.

Esos números dan el índice donde de la línea que debe de estar dibujada. Hay un método que las revisa. Y le otorga el punto al que realizó la última línea.

* Matriz
Para desarrollar la matriz se implementó un for por 9 veces y luego otros for ahí adentro que igual se repite 9 nueves. Hay una lista enlazada creada previamente que contiene otras listas, y cada lista está hecha de 0 y 1. Por lo tanto cuando se recorre la matriz cada vez que se encuentra un "1" va a generar un punto y cuando es un "0" se lo va a saltar. Esto con el fin de que los puntos a crear se encuentren separados y se pueda jugar.

**Problemas sin resolver**
No se logró que el sistema reconociera las figuras diferentes de cuadrados, así mismo no se resolvió el poder inhabilitar el área coloreada. 

**HTML**
https://github.com/cookiesvillalobos/Dots/blob/master/HTML.zip