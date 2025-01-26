![imagen](https://github.com/user-attachments/assets/f03feb96-e053-4586-9cd0-87521719e39c)

### Propósito:
Controla el movimiento del robot en una trayectoria, utilizando los subsistemas de cinemática directa e inversa, control de ruedas y odometría.

### Descripción:
- Calcula velocidades de ruedas (vi, vd) a partir de velocidades deseadas (v, w).
- Controla las ruedas usando `PieroControladoV`.
- Monitorea la odometría del robot para graficar la trayectoria en XY.

### Componentes clave:
- Subsistemas: `MCI`, `PieroControladoV`, `MCD`, `Odómetria`.

### Funcionamiento:
1. Se introduce una velocidad deseada (lineal y angular).
2. Los subsistemas calculan las velocidades de las ruedas y controlan el movimiento.
3. La odometría se registra y se grafica la posición del robot.

![ControlVehiculo Simulación](https://github.com/user-attachments/assets/d784e8a0-5e8b-49c0-a32a-8ac246490bd2)

[![Video](https://img.youtube.com/vi/c0NiLwVhUh4/0.jpg)](https://youtube.com/shorts/c0NiLwVhUh4)
