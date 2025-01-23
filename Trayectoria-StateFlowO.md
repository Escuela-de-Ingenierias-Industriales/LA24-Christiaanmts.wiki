![imagen](https://github.com/user-attachments/assets/3a65a681-6124-4fe3-be7f-3555cf9fef7f)

### Propósito:
Controlar la orientación del robot mientras sigue una trayectoria mediante un controlador PID integrado con StateFlow.

### Descripción:
- Este modelo introduce un controlador PID adicional para ajustar la orientación angular del robot en cada punto de la trayectoria.
- Utiliza `StateFlow` para gestionar transiciones entre diferentes comportamientos del robot, como avanzar o girar.
- El subsistema `Odometría` monitorea continuamente la posición y orientación.

### Funcionamiento:
1. La orientación actual se compara con la deseada.
2. El controlador PID ajusta las velocidades angulares para corregir desviaciones.
3. El robot sigue la trayectoria y ajusta su orientación en tiempo real.

### Componentes clave:
- Subsistemas: `PID`, `StateFlow`, `MCI`, `PieroControladoV`, `MCD`, `Odometría`.
- Salida visual: Gráfico XY y orientación angular.

---
