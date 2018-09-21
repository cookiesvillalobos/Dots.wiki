Proyecto I – Dots 
Instituto Tecnológico de Costa Rica 
Área de Ingeniería en Computadores 
Algoritmos y Estructuras de Datos I (CE 1103) 
Segundo Semestre 2018 Valor 25%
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
<tr> <td>Celda 1</td> <td>Celda 2</td> <td>Celda 3</td> </tr>
</table>`
Prioridad 	Criticalidad 	Secuencia de uso 
1 	CU-CL1	CU-CL1
2 	CU-CL2	CU-CL2
3 	CU-SE6	CU-SE3
4 	CU-SE3	CU-SE7
5 	CU-SE1	CU-SE1
6 	CU-SE7	CU-CL3
7 	CU-CL3	CU-CL4
8 	CU-CL4	CU-SE5
9 	CU-SE2	CU-SE2
10	CU-SE5	CU-SE6
11	CU-SE4	CU-SE4




**Diagrama de clase**
------- Aquí lo que va es una imagen --------


**Descripción de las estructuras de datos desarrolladas**
------- Aquí van agregando conforme se van creando -------------


**Descripción detallada de los algoritmos desarrollados**
-------- Igual, conforme se crean se van agregando -------------

**Problemas encontrados (bugs)**