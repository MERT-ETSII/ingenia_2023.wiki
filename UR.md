En la etapa final del proceso de fabricación propuesto por la asignatura, se integra el brazo robótico. Después de que el AGV se haya cargado con las piezas defectuosas en su matriz de transporte y su información correspondiente, éste se dirige hacia la estación del UR10.

El brazo robot tiene la responsabilidad de tomar las piezas defectuosas de la matriz del AGV y clasificarlas según diferentes parámetros, como su material, tipo o código de error. Además, se encarga de distribuir las piezas dentro de su área de trabajo. El espacio de trabajo del UR10 puede ser configurado para llevar a cabo una variedad de tareas, como desechar las piezas, manipularlas para inspección visual o realizar procesos de mecanizado, entre otros. Para este proyecto, el equipo de la asignatura ha decidido utilizar una función simple, que consiste en distribuir las piezas según instrucciones específicas dentro del área de trabajo.

El UR10 está equipado con una muñeca configurable que permite la incorporación de diferentes herramientas según las necesidades del proceso de fabricación. En este caso, el equipo de la asignatura ha desarrollado dos modelos de pinzas en la primera parte del proyecto, y ambas pinzas estarán disponibles en una estación de acoplamiento para que el brazo robótico pueda utilizarlas según las necesidades del proceso de fabricación.

![Pinzas desarroladas en la INGENIA del curso 2022/2023](https://github.com/MERT-ETSII/ingenia_2023/assets/62205056/54b990e4-1a4e-4e77-802a-845cc4c01a1c)

# Descripción general de las operaciones
La actividad del robot es compleja y requiere conocimientos de programación, geometría y robótica. Una vez el AGV avisa de que es posible comenzar la descarga de piezas defectuosas de su matriz, el UR debe ubicar en el espacio de la planta el punto concreto en el que se encuentra el AGV. También debe decidir qué pinza emplear para la recogida de piezas y finalmente debe arrancar una rutina de recogida de piezas y disposición en la estación de trabajo (Pick and place).

Para abordar esta problemática se decide segmentarla en tres bloques más pequeños interconectados entre sí: el posicionamiento, el cambio de pinza y la operación de _Pick and place_. 

## Posicionamiento
Es la tarea que establece procedimiento claro y unívoco a través del cual, el brazo robótico ha de ser capaz de localizar la posición y orientación del AGV respecto de su sistema de referencia. Es decir, el UR conoce un espacio aproximado (marcado por una marca VL) en la que el AGV estacionará cerca de la estación de trabajo. No obstante, el propio sistema cuenta con errores de ubicación y jamás podrá situarse en un punto idéntico al comandado, siempre estará un poco más aleja y/o desviado de la posición de referencia.

![Situación de posicionamiento](https://github.com/MERT-ETSII/ingenia_2023/assets/62205056/e0ba4ffe-8124-44a2-b4f8-9942ed9c5914)

Para ubicar la posición real del AGV respecto de la posición de referencia, el brazo robot debe efectuar dos operaciones secuenciadas una detrás de otra: el barrido y la orientación.

### Barrido
Una vez que el AGV indica que ha llegado al espacio de referencia, el UR debe conocer qué distancia aproximada se encuentra de la posición de referencia y con qué grado de giro está orientado. Es decir, el UR tiene que detectar una referencia identificativa de la posición del AGV. Ésta es una la marca L empleada por los alumnos de años anteriores.

La marca L está situada en una esquina de la matriz del AGV y mide aproximadamente 10 cm de altura. Esta marca puede ser detectada gracias a la acción de los sensores TOF incorporados en cada pieza.
El barrido es una trayectoria paralela al suelo que se encuentra programada de antemano y mantiene siempre una elevación constante. Esta trayectoria está planteada para cubrir la ubicación aproximada de la marca L y mantiene una distancia aproximada entre el sensor TOF de los gripper y la matriz del AGV de 30 cm. Cuando la distancia medida por el TOF sea inferior a 30 mm, se habrá detectado un punto de la marca L y el UR guardará inmediatamente su posición en el sistema de referencia global.

El UR continuará con la trayectoria de barrido guardando todos los puntos en los que se produzca una medida inferior a 30 cm hasta finalizarla completamente. Se ha escogido una trayectoria de onda cuadrada por ser fácilmente parametrizable a través de desplazamientos incrementales ($\Delta x$ y $\Delta y$) en el sistema de referencia global.

![Estrategia de barrido propuesta](https://github.com/MERT-ETSII/ingenia_2023/assets/62205056/25f0ffb7-457e-4279-8690-67915dac16ea)

### Orientación
Con un conjunto de al menos 3 puntos identificados en el sistema de referencia global, se pueden operar estas posiciones para obtener una matriz de traslación-rotación (TR) que sirva para establecer una correspondencia entre cada punto de la matriz del AGV y su posición en el sistema de referencia global.

En este caso, el procedimiento consiste en trazar dos rectas perpendiculares. Con las ecuaciones de cada recta se pueden hallar las coordenadas de la esquina ($x_c$,$y_c$) de la marca L en el sistema de referencia global. Las coordenadas de la esquina (x_c,y_c) están ya definidas respecto al origen del sistema de referencia global y constituyen un vector de traslación $\vec{T}$:

$\vec{T}=\left[x_c,y_c,z_c\right]$

Donde $z_c$ vale cero al no considerarse cambios significativos de cota respecto al origen de coordenadas del sistema de referencia global.

El ángulo de orientación $\theta$ se calcula a partir del producto escalar de uno de los vectores directores de las rectas trazadas sobre la marca L con uno de los vectores directores del sistema de referencia global. Es decir:

$Cos\theta=\frac{\vec{u}·\vec{x}}{|u|·|x|}$

Donde $\vec{u}$ es el vector director de una de las rectas trazadas sobre la marca L y $\vec{x}$ es el vector director del eje X del sistema de referencia global.
Con el vector de traslación $\vec{T}$ y el ángulo de giro $\theta$ se puede obtener una matriz TR que defina el cambio de base entre las coordenadas de cada pieza sobre el AGV y las coordenadas en el sistema global:

![Descomposición de la matriz TR](https://github.com/MERT-ETSII/ingenia_2023/assets/62205056/c9c761c5-5924-4de2-ba46-04e0d20124a1)

La operación de este tipo de matrices resulta un tanto compleja, para operaciones que únicamente necesitan del cambio de coordenadas entre dos sistemas de referencia. Por este motivo, aprovechando que se conoce la definición del sistema de referencia global y que el UR10 permite la operación a través de vectores de posición, el cambio de coordenadas entre los sistemas de referencia global y del AGV queda definido por un [Vector de Rodrigues](https://es.wikipedia.org/wiki/F%C3%B3rmula_de_rotaci%C3%B3n_de_Rodrigues) de la forma:

$VR=[\vec{T}_{3x1}, 0, 0, \theta]$

Este vector será compatible con la definición de poses en Polyscope, y simplificará el paso entre ambos sistemas de coordenadas.