![imagen](https://github.com/user-attachments/assets/3a65a681-6124-4fe3-be7f-3555cf9fef7f)

Se puede observar que el modelo se basa en el modelo TrayectoriaStateFlow, pero en el que añadimos una realimentación al sistema para controlar la orientación. Además añadimos un controlador PD para mejorar la respuesta del sistema. En primer lugar, podemos analizar cómo se ha modificado el diagrama de estados:

![imagen](https://github.com/user-attachments/assets/838d76b3-26e3-469e-a488-a9818c9cc91c)

Este diagrama se basa en el modelo TrayectoriaStateFlow, pero modificando las variables de salida para poder controlar la orientación en vez de enviar directamente la velocidad angular. En este diagrama se refleja cómo evoluciona la orientación de Piero en el seguimiento de la trayectoria.

En cuanto al controlador PD integrado, este tiene las siguientes características: 

![imagen](https://github.com/user-attachments/assets/6ccf4dea-e194-43b7-8696-e408987f1518)

Este controlador es suficientemente bueno para poder alcanzar los objetivos, por lo que lo mantendremos así. Para comprobar la correcta implementación del modelo, realizaremos una simulación:

![imagen](https://github.com/user-attachments/assets/ab90abf0-19ee-4a37-ba22-8208a5287783)

Podemos ver cómo este método mejora mucho la trayectoria respecto al anterior. Aunque se denota un comportamiento oscilatorio al realizar los giros, el sistema se establece rápido, por lo que podemos denotarlo como un método correcto para el control de trayectorias, siempre que se realice el control de orientación.

### Propósito:
Controlar la orientación del robot mientras sigue una trayectoria mediante un controlador PD integrado con StateFlow.

### Descripción:
- Este modelo introduce un controlador PD adicional para ajustar la orientación angular del robot en cada punto de la trayectoria.
- Utiliza `StateFlow` para gestionar transiciones entre diferentes comportamientos del robot, como avanzar o girar.
- El subsistema `Odometría` monitorea continuamente la posición y orientación.

### Funcionamiento:
1. La orientación actual se compara con la deseada.
2. El controlador PD ajusta las velocidades angulares para corregir desviaciones.
3. El robot sigue la trayectoria y ajusta su orientación en tiempo real.

### Componentes clave:
- Subsistemas: `PID`, `StateFlow`, `MCI`, `PieroControladoV`, `MCD`, `Odometría`.
- Salida visual: Gráfico XY y orientación angular.

---
