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

![XY Graph ControlVehiculo](https://github.com/user-attachments/assets/5814a0ab-aa3b-4de7-a9a8-a373963de379)

![ControlVehiculo Simulación](https://github.com/user-attachments/assets/4655702f-b9a6-4277-9b1d-97b0dd5fea6d)

[![Video](https://img.youtube.com/vi/wAxlcbBkZiQ/0.jpg)](https://youtube.com/shorts/wAxlcbBkZiQ)

