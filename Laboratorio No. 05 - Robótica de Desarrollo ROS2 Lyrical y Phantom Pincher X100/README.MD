# Laboratorio No. 05 – Cinemática del robot Phantom X Pincher X100

## 1. Introducción

En este laboratorio se trabaja con el manipulador robótico Phantom X Pincher X100, utilizando ROS 2 Lyrical Luth como entorno principal de desarrollo y RViz como herramienta de visualización y verificación del comportamiento del robot.

El propósito de la práctica es comprender el funcionamiento del manipulador desde una perspectiva tanto física como computacional. Para ello, se desarrollan diferentes programas que permiten controlar sus articulaciones, estudiar sus movimientos, identificar sus características geométricas y aplicar los conceptos de cinemática directa e inversa.

A lo largo del laboratorio se implementan movimientos individuales, simultáneos y secuenciales, además de diferentes métodos de interpolación para generar trayectorias más suaves. También se estudian los errores articulares, la calibración de las posiciones de referencia y los límites seguros de operación.

Finalmente, se desarrollan aplicaciones que permiten almacenar y reproducir configuraciones articulares, realizar el trazado de figuras geométricas y ejecutar una coreografía robótica previamente programada.

Todo el desarrollo se realiza utilizando ROS 2 Lyrical Luth, siguiendo las condiciones establecidas en la guía del laboratorio.

### Fundamentos Cinemáticos del Control de Trayectorias
El modelado y programación de los manipuladores de la línea se sustenta en tres niveles de análisis cinemático:

1. **Cinemática Directa (FKM):** Determina la posición y orientación del efector final (TCP) respecto al sistema de referencia base $\{0\}$ a partir de las coordenadas articulares $q = [q_1, \dots, q_n]^T$, mediante la convención de **Denavit-Hartenberg (D-H)** y el producto de matrices de transformación homogénea:
   $$^0T_n(q) = {^0A_1}(q_1) \, {^1A_2}(q_2) \cdots {^{n-1}A_n}(q_n) = \begin{bmatrix} ^0R_n & ^0p_n \\ 0^T & 1 \end{bmatrix}$$
2. **Cinemática Inversa (IKM):** Calcula el vector articular $q$ requerido para alcanzar una pose cartesiana objetivo $(P_{ee}, R_{ee})$. En los robots de 6 GDL con muñeca esférica se aplica el **desacoplo cinemático**: primero se halla el centro de la muñeca $P_c = P_{ee} - d_6 \cdot \vec{a}$ para resolver $(q_1, q_2, q_3)$ geométricamente, y posteriormente se determinan $(q_4, q_5, q_6)$ a partir de la matriz de orientación $^3R_6 = (^0R_3)^T \, {^0R_6}$[cite: 18].
3. **Cinemática Diferencial y Singularidades:** Relaciona las velocidades articulares $\dot{q}$ con las velocidades lineal y angular del TCP mediante la matriz **Jacobiana** $J(q)$:
   $$\dot{X} = \begin{bmatrix} \vec{v} \\ \vec{\omega} \end{bmatrix} = J(q)\dot{q}$$
   Cuando $\det(J(q)) = 0$ (por ejemplo, al alinear los ejes 4 y 6 de la muñeca en el ABB IRB 140), el robot entra en una **configuración singular**, perdiendo grados de libertad instantáneos y generando velocidades articulares elevadas; por ello las trayectorias críticas se validan previamente en simulación[cite: 13, 18, 19].

Además, la definición precisa de sistemas de referencia de herramienta (**TCP / `tooldata`**) y de usuario (**WorkObject / `wobjdata`**) permite calibrar los puntos de recogida, bandejas y *fixtures* de manera modular[cite: 12, 19].

## 2. Objetivos

- Identificar las articulaciones y los servomotores que componen el Phantom X Pincher X100.
- Determinar las dimensiones geométricas del manipulador.
- Implementar diferentes estrategias de movimiento articular.
- Analizar el comportamiento de los servomotores mediante procesos de calibración.
- Establecer límites seguros para cada articulación.
- Implementar interpolación lineal y polinómica para la generación de trayectorias.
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

- [Visualización y control Phantom X Pincher X100 con ROS 2](https://github.com/labsir-un/Robotica_2026-II_PhantomX_Pincher_X100_ROS2_Lyrical)
- [Kit Phantom X Pincher para ROS 2](https://github.com/labsir-un/KIT_Phantom_X_Pincher_ROS2.git)
- [Modelos tridimensionales del robot](https://github.com/labsir-un/3DModels_KIT_Phantom_Pincher_X100.git)

Estos repositorios proporcionan los recursos necesarios para visualizar el manipulador, establecer la comunicación con sus servomotores y consultar su geometría.

## 5. Desarrollo del laboratorio

### Actividad 1. Preparación del robot

Inicialmente se realiza la preparación del entorno de trabajo y del manipulador. Se verifica la conexión de los servomotores, la alimentación eléctrica y la comunicación con el sistema de control.

Posteriormente, se ejecutan los nodos necesarios para visualizar el robot en RViz. Esta etapa permite comprobar que el modelo virtual corresponde con la configuración física del manipulador y que las articulaciones responden correctamente a las instrucciones de control.

La verificación inicial es importante porque permite identificar posibles problemas de comunicación, configuración o correspondencia entre el modelo y el robot real antes de comenzar las pruebas de movimiento.

### Actividad 2. Identificación de motores y articulaciones

Se identifican las cinco articulaciones principales del Phantom X Pincher X100: base, hombro, codo, muñeca y pinza.

Para cada una se determina el identificador del servomotor DYNAMIXEL, su posición de referencia, el sentido positivo de movimiento y la función que cumple dentro del manipulador.

Esta identificación permite relacionar las instrucciones enviadas desde el programa con los movimientos físicos del robot.

**Tabla de identificación:**

| Articulación | ID DYNAMIXEL | Referencia | Sentido positivo | Función |
|---|---|---|---|---|
| Base | [Dato] | [Dato] | [Dato] | Orientación del brazo |
| Hombro | [Dato] | [Dato] | [Dato] | Movimiento del primer eslabón |
| Codo | [Dato] | [Dato] | [Dato] | Movimiento del segundo eslabón |
| Muñeca | [Dato] | [Dato] | [Dato] | Orientación del efector final |
| Pinza | [Dato] | [Dato] | [Dato] | Apertura y cierre |

### Actividad 3. Medición del robot

En esta actividad se estudia la geometría del manipulador para obtener las dimensiones necesarias en el desarrollo de los modelos cinemáticos.

Las mediciones se realizan utilizando [indicar si se utilizó el robot físico o los modelos STL]. Se consideran la altura de la base, las distancias entre articulaciones consecutivas, las longitudes de los eslabones, la distancia hasta el punto de referencia de la herramienta (TCP) y las dimensiones principales de la pinza.

Estos valores permiten representar matemáticamente la estructura del robot y establecer los sistemas de coordenadas que posteriormente se utilizan en la cinemática.

**Registro de dimensiones:**

| Parámetro | Dimensión |
|---|---|
| Altura de la base | [Dato] mm |
| Longitud del primer eslabón | [Dato] mm |
| Longitud del segundo eslabón | [Dato] mm |
| Longitud del tercer eslabón | [Dato] mm |
| Distancia hasta el TCP | [Dato] mm |
| Dimensiones de la pinza | [Dato] mm |

Se incluye el siguiente diagrama geométrico para representar las dimensiones, los ejes articulares y los sistemas coordenados utilizados.

**Diagrama geométrico:** 

![Diagrama geométrico del robot](images/diagrama_geometrico.png)

### Actividad 4. Movimiento individual de articulaciones

Se desarrolla un programa que permite seleccionar una articulación y establecer su posición angular de manera independiente.

Se realizan pruebas sobre la base, el hombro, el codo, la muñeca y la pinza, enviando al menos tres posiciones diferentes para cada una. Después de cada prueba, el robot regresa a su posición de referencia.

Esta actividad permite comprender la relación entre los valores articulares enviados desde el programa y el movimiento observado físicamente en el manipulador y en RViz.

### Actividad 5. Calibración de cero y error articular

Se evalúa la precisión de las articulaciones comparando las posiciones angulares solicitadas con las posiciones reportadas por los servomotores.

Para cada articulación se establecen cinco posiciones de prueba dentro de su rango seguro. Se registran los valores deseados y medidos para calcular el error articular mediante:

\[
e_q=q_{\text{deseado}}-q_{\text{medido}}
\]

A partir de estos resultados se determinan el error máximo, el error promedio y el desplazamiento de cero.

La información obtenida permite identificar diferencias entre la referencia utilizada por el programa y el comportamiento real de los servomotores. Con base en ello se implementa la corrección de cero correspondiente.

Se generan gráficas que permiten comparar las posiciones deseadas y medidas para cada articulación.

### Actividad 6. Determinación de límites seguros

Se determinan experimentalmente los rangos de operación seguros de cada articulación, evitando alcanzar los topes mecánicos del manipulador.

Los límites establecidos se incorporan al programa de control para impedir que se envíen posiciones fuera del rango permitido.

| Articulación | Límite inferior | Límite superior | Margen de seguridad |
|---|---:|---:|---|
| Base | [Dato] | [Dato] | [Dato] |
| Hombro | [Dato] | [Dato] | [Dato] |
| Codo | [Dato] | [Dato] | [Dato] |
| Muñeca | [Dato] | [Dato] | [Dato] |
| Pinza | [Dato] | [Dato] | [Dato] |

Esta validación es fundamental para proteger los componentes mecánicos y garantizar que los movimientos programados puedan ejecutarse sin comprometer la integridad del robot.

### Actividad 7. Movimiento simultáneo

Se implementa el movimiento simultáneo de las articulaciones del manipulador, enviando una configuración completa para que los diferentes servomotores realicen sus desplazamientos de manera coordinada.

Se utilizan las cinco configuraciones propuestas en la guía del laboratorio:

1. (0, 0, 0, 0, 0).
2. (25, 25, 20, -20, 0).
3. (-35, 35, -30, 30, 0).
4. (85, -20, 55, 25, 0).
5. (80, -35, 55, -45, 0).

Los primeros cuatro valores corresponden a las articulaciones del brazo y el quinto representa la posición de la pinza.

Durante las pruebas se verifica que cada configuración respete los límites seguros previamente establecidos. Cuando alguna posición no resulta adecuada para el robot utilizado, se realiza la modificación correspondiente y se justifica el cambio.

### Actividad 8. Movimiento secuencial

Se realiza una prueba de movimiento utilizando una de las configuraciones de la actividad anterior, pero esta vez las articulaciones se desplazan individualmente siguiendo un orden determinado:

1. Base.
2. Hombro.
3. Codo.
4. Muñeca.
5. Pinza.

El objetivo es observar cómo cambia el comportamiento del manipulador cuando los movimientos se ejecutan de manera consecutiva en lugar de realizarse simultáneamente.

Se comparan ambos métodos considerando el tiempo de ejecución, la trayectoria descrita por el TCP y la suavidad del movimiento.

Esta comparación permite comprender las diferencias entre una estrategia de control coordinada y una estrategia basada en movimientos independientes.

### Actividad 9. Interpolación de trayectorias

Se implementan dos métodos de interpolación para generar desplazamientos entre configuraciones articulares: interpolación lineal e interpolación cúbica o quíntica.

La interpolación lineal permite calcular posiciones intermedias mediante una variación proporcional al tiempo. Por otra parte, la interpolación polinómica permite controlar las condiciones de velocidad y aceleración, favoreciendo movimientos más suaves.

Se utilizan ambos métodos para desplazar el robot entre dos configuraciones suficientemente separadas, respetando los límites articulares durante toda la trayectoria.

Finalmente, se generan gráficas de posición angular en función del tiempo para comparar el comportamiento de los métodos implementados.

### Actividad 10. Trayectoria sinusoidal de una articulación

Se selecciona una articulación del manipulador para generar un movimiento periódico mediante una función sinusoidal:

\[
q(t)=q_0+A\sin(2\pi ft)
\]

Donde:

- \(q_0\) representa la posición central del movimiento.
- \(A\) corresponde a la amplitud de oscilación.
- \(f\) representa la frecuencia.
- \(t\) corresponde al tiempo.

Se realizan cuatro pruebas combinando dos amplitudes y dos frecuencias diferentes. Los parámetros se seleccionan de manera que la trayectoria permanezca dentro de los límites seguros de la articulación.

Para cada prueba se comparan las posiciones deseadas y medidas, calculando el error máximo y el error cuadrático medio.

Este procedimiento permite analizar cómo influyen la amplitud y la frecuencia en la respuesta del servomotor.

### Actividad 11. Cinemática directa

Se desarrolla el modelo matemático de cinemática directa del Phantom X Pincher X100 utilizando la convención de Denavit-Hartenberg.

A partir de los parámetros geométricos del robot se construyen las matrices de transformación homogénea correspondientes a cada articulación. Mediante la multiplicación de estas matrices se obtiene la transformación entre la base del manipulador y el TCP.

El modelo recibe las posiciones articulares:

\[
q_1,\ q_2,\ q_3,\ q_4
\]

Y calcula la posición y orientación del efector final:

\[
x,\ y,\ z,\ roll,\ pitch,\ yaw
\]

Se evalúa el modelo utilizando las cinco configuraciones de la actividad 7 y se comparan los resultados matemáticos con las posiciones observadas en RViz.

Esta actividad permite comprobar si el modelo geométrico representa adecuadamente el comportamiento del manipulador.

### Actividad 12. Cinemática inversa

Se implementa un modelo de cinemática inversa capaz de determinar las posiciones articulares necesarias para alcanzar una ubicación cartesiana determinada.

La función recibe las coordenadas:

\[
x,\ y,\ z,\ \theta
\]

Y calcula una configuración articular que permita alcanzar el punto solicitado.

Durante el desarrollo se consideran las diferentes soluciones geométricas posibles, incluyendo las configuraciones de codo arriba y codo abajo.

Adicionalmente, se incorporan validaciones para descartar soluciones que incumplan los límites articulares y para informar cuando una posición cartesiana no sea alcanzable.

Cuando existen varias soluciones válidas, se selecciona aquella que representa el desplazamiento más conveniente respecto a la configuración articular actual.

Se realizan al menos cinco pruebas con diferentes posiciones cartesianas para verificar el funcionamiento del algoritmo.

### Actividad 13. Enseñanza y repetición de poses

Se desarrolla un sistema de enseñanza que permite almacenar configuraciones articulares del robot y reproducirlas posteriormente.

El funcionamiento consiste en desplazar el manipulador hasta una posición determinada, registrar sus valores articulares y asignarle un nombre para identificarla.

Las poses se almacenan en un archivo YAML, permitiendo conservar la información incluso después de finalizar la ejecución del programa.

El sistema contempla el almacenamiento de al menos ocho configuraciones, su reproducción en el orden registrado, la modificación del tiempo de transición entre posiciones y la posibilidad de detener la secuencia.

Esta funcionalidad facilita la programación de movimientos repetitivos sin necesidad de introducir manualmente cada posición durante todas las ejecuciones.

### Actividad 14. Trazado de una figura

Se implementa una trayectoria cartesiana para que el Phantom X Pincher X100 realice el trazado de una figura geométrica.

La figura seleccionada es **[indicar triángulo, cuadrado, círculo o iniciales del equipo]**.

Para construir la trayectoria se definen diferentes puntos en el espacio cartesiano que representan los vértices o posiciones intermedias de la figura.

Posteriormente, se utiliza el modelo de cinemática inversa para transformar cada punto cartesiano en una configuración articular válida.

El robot ejecuta la secuencia de movimientos procurando mantener una trayectoria continua y respetar los límites seguros de operación.

El trazado se realiza mediante [indicar si se utilizó un marcador físico o una representación virtual en RViz].

### Actividad 15. Reto final: coreografía robótica

Como actividad final se desarrolla una coreografía para el Phantom X Pincher X100, utilizando una de las composiciones musicales propuestas en la guía.

**Canción seleccionada:** [Nombre de la canción].

La coreografía se programa mediante una secuencia de movimientos que involucra las cinco articulaciones del manipulador: base, hombro, codo, muñeca y pinza.

Los cambios de posición se sincronizan con momentos identificables de la canción, estableciendo una secuencia de movimientos que permite relacionar el comportamiento del robot con el ritmo musical.

Se verifica que la coreografía tenga una duración mínima de 45 segundos, comience y finalice en una posición segura y respete los límites articulares durante toda la ejecución.

Una vez iniciada la secuencia, el programa debe ejecutarla de manera autónoma, sin intervención manual.

## 6. Resultados

En esta sección se presentan las evidencias obtenidas durante el desarrollo de las actividades del laboratorio.

Se incluyen las mediciones geométricas, los registros de calibración, las gráficas de comportamiento articular, las trayectorias generadas y las pruebas realizadas tanto en RViz como en el robot físico.

También se incorporan los resultados de los modelos de cinemática directa e inversa, junto con los videos que permiten verificar el funcionamiento de los programas desarrollados.

**Evidencias del laboratorio:**

- Identificación de motores y articulaciones.
- Mediciones geométricas del manipulador.
- Movimiento individual de articulaciones.
- Calibración y análisis de errores.
- Determinación de límites seguros.
- Movimiento simultáneo y secuencial.
- Interpolación de trayectorias.
- Trayectoria sinusoidal.
- Validación de cinemática directa e inversa.
- Enseñanza y repetición de poses.
- Trazado de figuras geométricas.
- Coreografía robótica.

## 7. Conclusiones

El desarrollo de este laboratorio permite integrar los conceptos fundamentales de robótica y control de manipuladores mediante la implementación de diferentes estrategias de movimiento sobre el Phantom X Pincher X100.

La identificación de las articulaciones y la medición de la geometría constituyen la base para comprender la estructura del robot y desarrollar los modelos matemáticos necesarios para controlar su posición y orientación.

Por otra parte, las pruebas de movimiento individual, simultáneo y secuencial permiten observar las diferencias entre las distintas estrategias de control y comprender la importancia de coordinar adecuadamente las articulaciones.

Los procesos de calibración y determinación de límites seguros muestran la necesidad de considerar las características físicas de los servomotores y las restricciones mecánicas del manipulador antes de ejecutar cualquier trayectoria.

La implementación de interpolaciones y movimientos sinusoidales permite estudiar la generación de trayectorias y la respuesta de las articulaciones ante diferentes referencias de movimiento.

Finalmente, los modelos de cinemática directa e inversa permiten relacionar el espacio articular con el espacio cartesiano, proporcionando las herramientas necesarias para desarrollar aplicaciones más complejas, como el almacenamiento de poses, el trazado de figuras y la ejecución de coreografías.

**Conclusión individual 1:** [Agregar reflexión personal sobre los conocimientos adquiridos, las dificultades encontradas y los resultados obtenidos].

**Conclusión individual 2:** [Agregar reflexión personal del segundo integrante].

## 8. Ejecución del proyecto

Para ejecutar los programas desarrollados se debe contar con Ubuntu 26.04 LTS y ROS 2 Lyrical Luth correctamente instalados y configurados.

Primero, se debe ingresar al espacio de trabajo del proyecto y compilar los paquetes:

```bash
cd ~/ros2_ws
colcon build
```

Posteriormente, se carga el entorno de trabajo:

```bash
source install/setup.bash
```

Finalmente, se ejecutan los nodos correspondientes a cada actividad mediante los comandos `ros2 run` o `ros2 launch`, según la configuración de los paquetes desarrollados.

**Nota:** Los nombres de los paquetes, ejecutables y archivos de lanzamiento deben ajustarse a la estructura real del repositorio.

## 9. Consideraciones de seguridad

Durante las pruebas se tienen en cuenta las siguientes recomendaciones:

- Verificar que el robot se encuentre en una posición segura antes de iniciar cualquier movimiento.
- Respetar los límites articulares definidos experimentalmente.
- Utilizar trayectorias interpoladas para movimientos de gran amplitud.
- Verificar las configuraciones en RViz antes de ejecutarlas en el robot físico.
- No sujetar ni bloquear manualmente el manipulador mientras los servomotores estén energizados.
- Comprobar que las trayectorias programadas no generen movimientos que puedan comprometer la integridad del robot.

## 10. Entrega

El repositorio contiene los archivos necesarios para documentar y reproducir el desarrollo del laboratorio, incluyendo:

- Descripción de la solución implementada.
- Diagramas de flujo de las acciones del robot.
- Código fuente de las actividades.
- Plano de planta.
- Desarrollo matemático de la cinemática directa e inversa.
- Gráficas de calibración, interpolación y trayectoria sinusoidal.
- Videos de las pruebas experimentales.
- Video completo de la coreografía robótica.
- Conclusiones individuales de los integrantes.

Los videos deben comenzar con la introducción oficial del laboratorio LabSIR.

Se excluyen del repositorio las carpetas `build`, `install` y `log`, ya que corresponden a archivos generados durante el proceso de compilación y ejecución de ROS 2.

---

**Universidad Nacional de Colombia**  
**Asignatura:** Robótica  
**Periodo:** 2026-II  
**Laboratorio:** No. 05 – Cinemática del Phantom X Pincher X100
