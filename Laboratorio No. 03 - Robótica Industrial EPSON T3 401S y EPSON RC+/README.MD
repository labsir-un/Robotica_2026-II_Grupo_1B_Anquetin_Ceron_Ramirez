### Comparacion de robots

| Característica | Motoman MH6 | ABB IRB140 | EPSON T3-401S|
| ------------- | ------------- | ------------- | ------------- |
| Fabricante | Yaskawa | ABB | Epson |
| Tipo de robot | Articulado | Articulado | SCARA |
| Número de ejes | 8* | 6 | 4 |
| Carga máxima | 10 kg | 6 kg | 3 kg |
| Alcance horizontal | 1422 mm | 810 mm | 400 mm |
| Repetibilidad | ±0,08 mm | ±0,03 mm | ± 0,02 mm |
| Masa | 130 kg | 98 kg | 16 kg|
| Velocidad maxima | 2500 mm/s | 200-610 grados/s | 3700 mm/s|

Los manipuladores industriales EPSON T3-401S, Yaskawa Motoman MH6 y ABB IRB140 presentan diferentes configuraciones mecánicas que determinan sus capacidades y aplicaciones dentro de la industria. El EPSON T3-401S, al ser un robot tipo SCARA, está orientado principalmente a tareas de ensamblaje, clasificación y manipulación de objetos que requieren movimientos rápidos y precisos en un espacio de trabajo reducido. En contraste los robots Motoman MH6 y ABB IRB140 poseen configuraciones articuladas de seis grados de libertad, lo que les proporciona mayor flexibilidad para realizar movimientos y orientaciones en el espacio tridimensional. Estas características los hacen adecuados para aplicaciones industriales más variadas, como manipulación de materiales, soldadura, procesado y ensamblaje.

### Posiciones de Home

<div align="center">
  <img width="285" height="337" alt="aleramirezgo" alt="Posicion del robot, tomada del simulador" src="./epsonHome.png" />
</div>

El robot EPSON T3-401S tiene una posición de reposo inicialmente, aunque esta puede ser editada por el usuario. En esta posición todos los valores q están en 0, lo que deja el manipulador completamente al frente (q1=q2=q4=0) y el único actuador prismático en su posición mas alta (q3=0).

### Movimientos Manuales del Robot EPSON RC+ 7.0

Para este robot no hay un Teach Pendant en la universidad, asi que lo que se uso para la mayoria de las acciones del robot es un computador de escritorio (el boton de emergencia si es independiente y sigue la misma funcionalidad de los robots mostrados hasta ahora). Dentro del propio computador los que se hace es manejar el robot desde el simulador con 2 opciones: Ya sea pasando comandos individuales via SPEL+ o usando los controles manuales/jog o el panel de operación del robot para desplazar los ejes o el TCP.

En el modo articular (Joint), es posible controlar individualmente cada una de las cuatro articulaciones del manipulador (J1, J2, J3 y J4), modificando sus posiciones mediante desplazamientos positivos o negativos. Por otro lado, en el modo cartesiano (World), el elemento terminal se desplaza respecto al sistema de coordenadas de referencia, permitiendo realizar traslaciones en los ejes X, Y y Z, así como rotaciones alrededor del eje vertical U.

### Niveles de velocidad y su identificacion

Tanto para simulación como para implementación había 2  maneras de controlar la velocidad colocando la velocidad especifica dentro del código para el robot (via comandos Accel y Speed) y colocando la ejecución en modo de baja potencia para garantizar que no se salga a velocidades altas.

### Funcionalidades principales y comunicación via EPSON RC+ 7.0

EPSON RC+ 7.0 es un entorno de desarrollo diseñado para la configuración, programación, simulación y operación de los manipuladores industriales Epson. Entre sus principales funcionalidades se encuentran la creación y edición de programas mediante el lenguaje SPEL+, la definición de posiciones, el control manual del robot dentro y fuera de la simulacion (mientras exista una conexion adecuada), la configuración de parámetros de operación y la ejecución de rutinas automatizadas.

La comunicación entre el computador y el manipulador se establece mediante una conexión USB con el controlador del robot a falta de un teach pendant. A través de esta conexión, el software permite transferir programas, enviar instrucciones de control y supervisar el estado del manipulador.

###Diagrama de flujo

Usar un for para los movimientos del brazo podría ser posible, pero a medida que se creaba el patrón no se encontró un patron matemático claro en los movimientos de los huevos, o al menos no un patrón que se pudiera trasladar a un for , por lo que el código no esta bien optimizado en ese aspecto, y los movimientos están puestos uno por uno. Lo que si se logro pasar a funcion es la carga y liberación de los huevos

### Codigo de la simulacion
El código fue subido de forma independiente como "lab3.txt", adjunto tambien va la version preliminar del archivo, la mayor diferencia entre este y el final es la localizacion del pallet, ya que ese tuvo que ajustarse para que entrara en el espacio de trabajo del robot real.
### Video de simulación y prueba
Link del video de demostracion: https://drive.google.com/drive/folders/1Ss0B2e5-F-fM8sR9ai5sdrOy_vKaVk-J

