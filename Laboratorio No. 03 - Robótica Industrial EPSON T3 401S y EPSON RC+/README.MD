### Comparacion de robots

| Característica | Motoman MH6 | ABB IRB140 | Epson |
| ------------- | ------------- | ------------- | ------------- |
| Fabricante | Yaskawa | ABB | Epson |
| Tipo de robot | Articulado | Articulado | |
| Número de ejes | 8* | 6 | |
| Carga máxima | 10 kg | 6 kg | |
| Alcance horizontal | 1422 mm | 810 mm | |
| Repetibilidad | ±0,08 mm | ±0,03 mm | |
| Masa | 130 kg | 98 kg | |

En 
### Posiciones de Home

Home 


### Movimientos Manuales del Robot

Los movimientos manuales del Robot son realizados via su teach pendant (aclaracion, el teach pendant de la imagen es el mismo modelo del que esta en la sala CAM pero no es exactamente ese).

<div align="center">
  <img width="285" height="337" alt="aleramirezgo" alt="Teach Pendant para el robot (mismo modelo pero no el que esta en sala CAM)" src="./tpYaskawa.jpg" />
</div>

Para operar el robot de forma manual es necesario prenderlo primero (verificar que los reles pertinentes esten prendidos, que el controlador este alimentado, colocar los diales donde deben estar, etc), luego se verifica que la llave este en el modo TEACH, seleccionar el modo de movimiento por articulaciones en la pantalla, y finalmente mover la articulación que se desee usando los botones del teach pendant. Para cambiar al espacio de trabajo se vuelve a la pantalla y se elige ese modo y el sistema de coordenadas que se va a utilizar (de flanche, TPC o de base) y otra vez se pasa a los botones para mover el robot

### Comunicación RoboDK-Motoman
1. El computador ejecuta RoboDK.
2. El computador establece conexión con el controlador del robot, comprobado via pingeo.
3. El controlador recibe las instrucciones de movimiento.
4. El controlador verifica las condiciones necesarias para ejecutar las órdenes.
5. Los servomotores accionan las articulaciones.
6. El robot realiza el movimiento solicitado.
7. El sistema devuelve información de posición y estado cuando el protocolo lo permite, dando señal de movimiento constante mediante el Teach Pendant.

### Comparacion RoboDK y Robotstudio

RobotStudio es en primer lugar un software para productos ABB, eso lo deja mas por debajo en términos de versatilidad, pero a cambio gana profundidad en los robots que utiliza, así como precisión vía los códigos en RAPID, en particular la modalidad de pasar código desde la simulación a RAPID y viceversa es maravilloso a la hora de iterar procesos, tambien es mas complicado de utilizar y pide proyectos en carpetas para funcionar correctamente.

RoboDK a cambio es mucho mas simple, permite traer una gran variedad de productos de varias marcas y ofrece la modalidad compartida de simulación por bloques y el uso de Python, un lenguaje mucho mas general y con mayor cantidad de librerías disponibles, dando opciones directas para la creación de puntos y caminos que requerían soluciones creativas o trabajo intenso en RobotStudio, también da los proyectos en archivos unicos.

En lo personal apoyo mas a RobotStudio en virtud de que los problemas de licencia fueron menores.

### Diagrama de flujo

<div align="center">
  <img width="285" height="337" alt="Diagrama de flujo" src="./Diagrama de flujo.jpg" />
</div>

### Codigo de la simulacion
El codigo fue subido de forma independiente como "prog2.txt".
### Video de simulación y prueba
Link del video de demostracion: https://www.youtube.com/watch?v=zOlbh4mJVK8

