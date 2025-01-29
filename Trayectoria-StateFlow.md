![imagen](https://github.com/user-attachments/assets/6ada9e4d-227a-4e70-bf7e-1f72f3444f0b)

Como podemos ver. la base de nuestro sistema resulta ser del modelo cinemático estudiado anteriormente, pero utilizando en este caso un diagrama de estados para establecer la trayectoria. La idea será establecer la misma trayectoria que en el método de control de relés, pero utilizando máquina de estados. El diagrama de estados tiene la siguiente forma: 

![imagen](https://github.com/user-attachments/assets/84c2b0e9-5e6f-487b-8f3c-9ddc2de73d34)

Como podemos ver, se establecen los estados necesarios para realizar correctamente los giros y los avances en la trayectoria, respetando las distancias. Para comprobar su funcionamiento realizaremos una simulación para ver los resultados:

![imagen](https://github.com/user-attachments/assets/ea9eee5d-c465-4843-a980-7e13cb1c03f7)

Podemos ver como los resultados no son buenos. Esto se debe a que la orientación no se realiza correctamente al no existir realimentación en el sistema. Por ello, mejoraremos este modelo añadiendo control de orientación (modelo Trayectoria StateFlowO).
### Propósito:
Permite al robot seguir una trayectoria compleja definida por estados y transiciones, utilizando un enfoque basado en diagramas StateFlow.

### Descripción:
- El bloque `Clase` define estados específicos para el robot, como avanzar, girar o detenerse.
- Cada estado se asocia con velocidades lineales y angulares calculadas mediante los subsistemas `MCI` y `MCD`.
- La odometría registra la posición y orientación del robot para ajustar su movimiento.

### Funcionamiento:
1. El robot comienza en un estado inicial, por ejemplo, "Avanzar".
2. Cuando se cumplen condiciones predefinidas, como alcanzar una coordenada específica, se realiza la transición al siguiente estado.
3. El movimiento y la posición se visualizan en tiempo real.

### Componentes clave:
- Subsistemas: `StateFlow`, `MCI`, `PieroControladoV`, `MCD`, `Odometría`.
- Salida: Gráfico XY y orientación.

También tenemos otra máquina de estados que está vinculada con las dimensiones de nuestro laboratorio, y es la siguiente: 

![imagen](https://github.com/user-attachments/assets/e5fdbef3-0090-42eb-9ca5-5eea8a6f83fd)
---
