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

### Niveles de velocidad y su identificacion

### Funcionalidades principales y comunicación EPSON RC+ 7.0

###Diagrama de flujo

### Codigo de la simulacion
El codigo fue subido de forma independiente como "lab3.txt".
### Video de simulación y prueba
Link del video de demostracion: [PENDIENTE]

