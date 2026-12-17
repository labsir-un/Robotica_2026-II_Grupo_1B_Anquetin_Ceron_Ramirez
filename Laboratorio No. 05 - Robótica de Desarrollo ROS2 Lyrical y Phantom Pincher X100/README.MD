# Laboratorio No. 05 – Cinemática del robot Phantom X Pincher X100

## 1. Introducción

En este laboratorio se trabaja con el manipulador robótico Phantom X Pincher X100, utilizando ROS 2 Lyrical como entorno principal de desarrollo via WSL 2 y RViz como herramienta de visualización y verificación del comportamiento del robot.

A lo largo del laboratorio se implementan movimientos individuales, simultáneos y secuenciales de diversa complejidad. También se estudian los errores articulares, la calibración de las posiciones de referencia y los límites seguros de operación.

## 2. Objetivos

- Identificar las articulaciones y los servomotores que componen el Phantom X Pincher X100.
- Determinar las dimensiones geométricas del manipulador.
- Implementar diferentes estrategias de movimiento articular.
- Analizar el comportamiento de los servomotores mediante procesos de calibración.
- Establecer límites seguros para cada articulación.
- Desarrollar los modelos matemáticos de cinemática directa e inversa.
- Implementar un sistema de almacenamiento y reproducción de poses.
- Generar trayectorias cartesianas para el trazado de figuras.
- Programar una coreografía robótica que integre los conocimientos adquiridos.

## 3. Herramientas y tecnologías utilizadas

Para el desarrollo de las actividades se utilizan las siguientes herramientas:

- **Ubuntu 26.04 LTS:** sistema operativo utilizado para ejecutar el entorno de desarrollo.
- **ROS 2 Lyrical Luth:** middleware utilizado para la comunicación y el control del robot.
- **Python 3:** lenguaje de programación empleado para desarrollar los algoritmos de control y cinemática.
- **RViz:** herramienta de visualización para observar el modelo tridimensional y verificar los movimientos.
- **Colcon:** herramienta utilizada para compilar los paquetes del espacio de trabajo de ROS 2.
- **Phantom X Pincher X100:** manipulador robótico utilizado durante las pruebas experimentales.

## 4. Repositorios de referencia

Para el desarrollo de la práctica se toman como referencia los siguientes repositorios proporcionados en la guía:

- [Instalacion general de ROS 2](https://github.com/labsir-un/Robotica_2026-II_Arquitectura_Funcionamiento_ROS2_Graph)
- [Visualización y control Phantom X Pincher X100 con ROS 2, Modelos tridimensionales del robot](https://github.com/labsir-un/Robotica_2026-II_PhantomX_Pincher_X100_ROS2_Lyrical)

Estos repositorios proporcionan los recursos necesarios para visualizar el manipulador, establecer la comunicación con sus servomotores y consultar su geometría.

## 5. Desarrollo del laboratorio

### Actividad 1. Preparación del robot

La instalacion y preparacion del robot siguen el procedimiento dado en clase, con la excepcion de no usar la Rasperry Pi o los componenetes dados para vision de maqia, ya que estos no  tienen nada que ver con este laboratorio y solo servirian para limitar el espacion de trabajo disponible para el robot. Para la verificacion del funcionamiento de los motores se uso Wizard proporcionado por dynamixel


Posteriormente, se ejecutan los nodos necesarios para visualizar el robot en RViz. Esta etapa permite comprobar que el modelo virtual corresponde con la configuración física del manipulador y que las articulaciones responden correctamente a las instrucciones de control.

La verificación inicial es importante porque permite identificar posibles problemas de comunicación, configuración o correspondencia entre el modelo y el robot real antes de comenzar las pruebas de movimiento.

### Actividad 2. Identificación de motores y articulaciones

Para las referencias se va a usar la posicion de home como el punto de comparacion para las direcciones de los servomotores, el punto de vista es desde la poscion que normalmente seria la de vission de maquina a menos que se indique lo contrario.

| Articulación | ID DYNAMIXEL | Referencia | Sentido positivo | Función |
|---|---|---|---|---|
| Base | 1 | AX-12A | Antihorario | Orientacion del resto del brazo |
| Hombro | 2 | AX-12A | avanza hacia el soporte | Movimiento del segundo eslabón |
| Codo | 3 | AX-12A | avanza hacia el soporte | Movimiento del tercer eslabón |
| Muñeca | 4 | AX-12A | avanza hacia el soporte | Orientación del efector final |
| Pinza | 5 | AX-12A | Cieera el gripper | Apertura y cierre de gripper |

### Actividad 3. Medición del robot

Para la medicion de las dimensiones del brazo se hicieron medidas directas sobre el manipulador. Estos valores permiten corroborar la estructura del robot y establecer los sistemas de coordenadas que posteriormente se utilizan en la cinemática.

**Registro de dimensiones:**

| Parámetro | Dimensión |
|---|---|
| Altura de la base | 83 mm |
| Longitud del primer eslabón | 45 mm |
| Longitud del segundo eslabón | 110 mm |
| Longitud del tercer eslabón | 105 mm |
| Distancia hasta el TCP | 113 mm |
| Dimensiones de la pinza | 28 mm |

Se incluye la siguiente fotografia del motor para demostrar como se tomaron las medidas:

<div align="center">
  <img width="285" height="337"  alt="Posicion del robot, tomada del simulador" src="home.jpg" />
</div>

### Actividad 4. Movimiento individual de articulaciones

Es en este punto donde se empezaron a encontrar problemas, algunos nacidos de WSL, otros por la diferencia entre el modelo disponible para RViz2. 

En primer lugar el ensamble del codigo no fue del todo confiable, gracias a la instalacion de VSC para Ubuntu 26.04 via WSL se logro obtener lo mas parecido a un navegador de archivos disponible para crear, verificar y modificar los archivos, gracias a varios ciclos de comprobacion solo fue necesario reemplazar o reescribir el codigo dentro de los archios un par de veces despues de que se intentara poner en funcionamiento el brazo, pero de esta etapa del proyecto quedo el problema de que usar el visualizador RViz2 con una consola e iniciacion diferentes.

Sin embargo el mayor problema fue el home de la simulacion, en retrospectiva es claro que esto se debia a que el modelo usado para la simulacion y el brazo real tienen el offset de 90 grados en la funcion del hombro de forma natural, pero solo vi esto tras una gran cantidad de tiempo intentando y fallando en arreglarlo. Gracias a este fallo no es posible usar las simulaciones de RViz2 para visualizar las posiiones reales.

<div align="center">
  <img width="600" height="337"  alt="Ejemplo Offset" src="EjemploOffset.png" />
</div>

Ante esto se decidio pasar del GUI casi por completo, en vez de esto se paso a usar un archivo .py cuyo codigo se va a enviar en forma de .txt para ejecutar tanto este punto como los siguientes (ue existiera el desaparicion ocasional del cursor dentro del GUI, RViz2, VSC y demas tambien es un factor). 

### Actividad 5. Calibración de cero y error articular

<div align="center">
  <img width="600" height="337"  alt="Ejemplo error" src="error.png" />
</div>

### Actividad 6. Determinación de límites seguros

Los limites establecidos se tomaron a partir de experimentación, esto se debe a que la simulación no era fiable para varios de ellos

| Articulación | Límite inferior | Límite superior |
|---|---:|---|
| Base | -125 | 110 | 
| Hombro | -70 | 32 | 
| Codo | -110 | 115 |
| Muñeca | -80 | 82 |
| Pinza | -55 | 40 |

La base es la que mayor rango de movimiento tiene dado que en ultima instancia no va a ser dañada por sus propios movimientos, e incluso el eslabon que esta inmediatamente por encima de ella tampoco va a lastimarse debido a la altura que tiene la base respecto al resto del kit, para el hombro, codo y muñeca la justificacion para tener margenes ligeramente menores hacia el extremo negativo es cuestion de probabilidad, el punto en el que se opera con mayor frecuencia es al centro del kit, por lo que en caso de que haya un exceso los golpes van a ocurrir en esta direccion, es por esto que el codo tambien tiene el menor limite superior, dado que en caso de que se exceda el golpe en articulaciones superiores sera el mas potente.

### Actividad 7. Movimiento simultáneo

Se implementa el movimiento simultáneo de las articulaciones del manipulador, enviando una configuración completa para que los diferentes servomotores realicen sus desplazamientos de manera coordinada. Se utilizan las cinco configuraciones propuestas en la guía del laboratorio:

1. (0, 0, 0, 0, 0).
2. (25, 25, 20, -20, 0).
3. (-35, 35, -30, 30, 0).
4. (85, -20, 55, 25, 0).
5. (80, -35, 55, -45, 0).

### Actividad 8. Movimiento secuencial

Se realiza una prueba de movimiento utilizando 2 configuraciones diferentes:

Configuración inicial: [-35.0, 30.0, -30.0, 30.0, 0.0]
Configuración final:   [30.0, 20.0, 40.0, -15.0, 25.0]

Esto en aras de ser mas realista para lo que seria las operaciones normales de un robot, la primera prueba sera con el cambio de movimientos siendo simultaneo, después regresara a la posición inicial (NO a home) y se desplazara un movimiento a la vez en este orden: Base, hombro, codo, muñeca y pinza.

Tiempo secuencial:  4.88 s
Tiempo simultáneo:  1.36 s

Al comparar los resultados se puede observar que el tiempo simultaneo es menos estable dado que todas las articulaciones se mueven a la vez, pero como se estan moviendo en direcciones conrarias entre si (base respecto a hombro y codo respecto a muñeca) la inercia se cancela en cierta medida. Esta es una paarticularidad de la eleccion de configuraciones usadas y no puede garantizarse

### Actividad 9. Interpolación de trayectorias

Durante esta actividad se compara dos métodos de interpolación de trayectorias articulares entre si: la interpolación lineal y la interpolación quíntica. Para ello se mueve el robot desde una posición inicial hasta una posición final utilizando ambos métodos y registra las posiciones deseadas y medidas de cada articulación. El objetivo de la actividad es analizar las diferencias entre ambos métodos y evaluar cuál proporciona un movimiento más suave y controlado. La interpolación lineal mantiene una variación constante de posición, mientras que la quíntica permite transiciones más suaves al inicio y al final del recorrido, reduciendo el jerk que experimenta el robot y la deformación que esto implica al niel del eje de los motores.

<div align="center">
  <img width="600" height="337"  alt="Ejemplo error" src="interpolaciones.png" />
</div>


### Actividad 10. Trayectoria sinusoidal de una articulación

La articulación elegida para las pruebas del sistema fue la base, dado que esta es la articulación que soporta la mayor cantidad de masa (y por lo general la mayor cantidad de momento transmitido) en el manipulador, se hizo que esta siguiera una trayectoria sinusoidal 4 veces y se tomaron esos resultados como se ve a continuacion.

<div align="center">
  <img width="600" height="337"  alt="Ejemplo error" src="senosoidales.png" />
</div>

### Actividad 11. Cinemática directa

mediante el método de Denavit-Hartenberg (DH). Para ello, define la función matriz_dh(), que construye las matrices de transformación homogénea a partir de los parámetros geométricos de cada articulación: longitud, desplazamiento y ángulos de rotación.

La función cinematica_directa() recibe los cuatro ángulos articulares en grados, los convierte a radianes y calcula las matrices de transformación de cada eslabón. Posteriormente, las multiplica para obtener la transformación total del robot, de la cual se extraen las coordenadas cartesianas \(x\), \(y\) y \(z\) del extremo del brazo, expresadas en metros.

Finalmente, el código calcula la orientación del extremo del robot mediante los ángulos de Euler Roll, Pitch y Yaw, expresados en grados. Como resultado, se obtiene la posición y orientación del efector final, además de la matriz de transformación total \(T\), que representa la configuración espacial del robot para los ángulos articulares ingresados.

### Actividad 14. Trazado de una figura

Se implementa una trayectoria cartesiana para que el Phantom X Pincher X100 realice el trazado de una figura geométrica.

La figura seleccionada es **[indicar triángulo, cuadrado, círculo o iniciales del equipo]**.

Para construir la trayectoria se definen diferentes puntos en el espacio cartesiano que representan los vértices o posiciones intermedias de la figura.

Posteriormente, se utiliza el modelo de cinemática inversa para transformar cada punto cartesiano en una configuración articular válida.

El robot ejecuta la secuencia de movimientos procurando mantener una trayectoria continua y respetar los límites seguros de operación.

El trazado se realiza mediante [indicar si se utilizó un marcador físico o una representación virtual en RViz].

### Actividad 15. Reto final: coreografía robótica

Como actividad final se desarrolla una coreografía para el Phantom X Pincher X100, utilizando una de las composiciones musicales propuestas en la guía.

**Canción seleccionada:**  El gato bailando Chipi Chipi.

En primer lugar se vio al gato baliar, y a partir de ahi se intento replicar como se movia el gato, sin embargo el programador no es buen bbaliarin, asi que se busco en su lugar tomar varios modelos de como baila el gato en las primeras porciones del video y mostrar eso.

**Video:**

Como se menciona en el mismo varias de las actividades no se crearon o no son atractivas visualmente,  debido a esto no se incluyeron para reducir el largo del video.

Link: [PENDIENTE]

## 7. Conclusiones

Alejandro: Este es el proyecto con mayor libertad, para bien y para mal. Tener a ROS2 como soporte es una gran forma de hacer que cada computador pueda tener la capacidad de simular y operar los Phantom con gran detalle, y poder transportarlos permite un mayor tiempo de operacion sin la necesidad de depender de las practicas libres; pero a cambio es necesario teer un gran dominio de los temas del curso y conocimiento tecnico mas alla del mismo solo para poder entregar los requisitos minimos del laboratorio.

Fue divertido :)


---

**Universidad Nacional de Colombia**  
**Asignatura:** Robótica  
**Periodo:** 2026-II  
**Laboratorio:** No. 05 – Cinemática del Phantom X Pincher X100
