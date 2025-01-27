![imagen](https://github.com/user-attachments/assets/68ccf9d7-3880-4d47-8a13-f2a9f7432b0f)

### Propósito:
El objetivo de este modelo es implementar el algoritmo Pure Pursuit para permitir que el robot siga una serie de puntos predefinidos en un espacio bidimensional.

### Descripción:
- El bloque de puntos de referencia ("Waypoints") define las posiciones deseadas para el robot.
- El algoritmo Pure Pursuit calcula las velocidades lineales y angulares necesarias para que el robot alcance los puntos de referencia de manera suave.
- La cinemática inversa (`MCI`) traduce las velocidades calculadas en comandos para las ruedas individuales.
- La cinemática directa (`MCD`) permite monitorear el movimiento del robot y calcular su posición mediante el subsistema de odometría.

### Funcionamiento:
![PurePursuitS SImulación](https://github.com/user-attachments/assets/44158d5f-4e8f-4dd8-861d-abc426439197)

1. El algoritmo Pure Pursuit toma como entrada la posición actual del robot y los puntos deseados.
2. Calcula las velocidades necesarias para minimizar el error entre la posición actual y el objetivo inmediato.
3. La posición y trayectoria del robot se grafican en el bloque `XY Graph` para visualización.
![XY Graph PurePursuitS](https://github.com/user-attachments/assets/72d11db3-de17-4933-964d-202dedf9f2ca)

### Componentes clave:
- Bloques: `Waypoints`, `MCI`, `PieroControladoV`, `MCD`, `Odometría`.
- Salida visual: Gráfico XY.

También hay un modelo con el mismo objetivo al descrito pero usando una función de Matlab. Adjunto foto:

![imagen](https://github.com/user-attachments/assets/fddd392e-ebbe-48da-a82d-d49f6f8c6fa0)
 
---