![imagen](https://github.com/user-attachments/assets/7481ed15-a4d2-45b4-b6e0-d3c8288fd1eb)

Este modelo se basa en el modelo cinemático estudiado con anterioridad, pero en vez de añadir unas velocidades constantes se establece una trayectoria utilizando la herramienta Signal Editor para crear escenarios. Podemos ver que existen 2 tipos de escenarios, en mi caso usaré V2 y W2, que son los específicos de mi casa. Estos escenarios tienen la siguiente forma: 

V2:

![imagen](https://github.com/user-attachments/assets/b8949e4c-480b-49ce-8d9f-a90f93af4eb0)


W2:
![imagen](https://github.com/user-attachments/assets/dee9605b-a015-4bb5-9edf-c3d210eb0bec)

Estas escenas representan la evolución de la velocidad lineal y angular en el tiempo, de modo que al finalizar se debe de haber completado la trayectoria deseada.

![imagen](https://github.com/user-attachments/assets/0d70b5d2-e346-4b9e-884f-808f02aa4a38)

Podemos ver que la trayectoria es correcta y acorde con lo esperado. Además, podemos ver que los giros se realizan de forma consistente y no existen oscilaciones, por lo que parece un buen método para el control de trayectorias. Como único inconveniente podemos encontrar la dificultad de realizar los escenarios para trayectorias más complejas, pero los resultados, por lo general, son bastante buenos.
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

