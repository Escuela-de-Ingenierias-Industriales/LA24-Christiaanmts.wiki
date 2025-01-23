![imagen](https://github.com/user-attachments/assets/6ada9e4d-227a-4e70-bf7e-1f72f3444f0b)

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

La máquina de estados está vinculada con las dimensiones de nuestro laboratorio, y es la siguiente: 

![imagen](https://github.com/user-attachments/assets/e5fdbef3-0090-42eb-9ca5-5eea8a6f83fd)
---
