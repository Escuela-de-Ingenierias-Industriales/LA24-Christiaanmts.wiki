![imagen](https://github.com/user-attachments/assets/64c2bd2f-189c-4c79-b3f5-12785e0f29b6)

### Propósito:
Simula el seguimiento de una trayectoria utilizando un parámetro de velocidad lineal (v) y velocidad angular (w) como entrada.

### Descripción:
- El bloque `Salida1` genera una señal de referencia para las velocidades lineales y angulares.
- Los subsistemas `MCI` y `MCD` convierten estas velocidades en comandos para las ruedas del robot.
- La odometría permite visualizar el movimiento del robot y su trayectoria.

### Funcionamiento:
1. Las velocidades lineales y angulares se introducen como referencias.
2. Los comandos se traducen en movimientos de las ruedas.
3. La posición y orientación del robot se actualizan y grafican.

### Componentes clave:
- Bloques: `Salida1`, `MCI`, `MCD`, `Odometría`.
- Salida visual: Gráfico XY.

