![imagen](https://github.com/user-attachments/assets/31536d4a-c59c-4a74-bd94-f5cf685a96e8)

### Propósito:
Permite al robot seguir una trayectoria predeterminada mientras evita obstáculos detectados en su camino.

### Descripción:
Este modelo combina las capacidades de navegación y detección de obstáculos. Los sensores del robot detectan objetos cercanos, y el sistema ajusta dinámicamente la trayectoria para esquivarlos mientras registra la odometría. Este modelo es clave para ambientes no estructurados.

### Componentes clave:
- Subsistemas: `sensores`, `MCI`, `MCD`, `Odómetria`.
- Bloques de decisión para ajustar velocidades.

### Funcionamiento:
![TrayectoriaObstaculos Simulación](https://github.com/user-attachments/assets/2640f703-adf6-4c5c-b8ba-2df40fc748da)

1. El robot sigue una trayectoria definida por puntos.
2. Los sensores detectan obstáculos a una distancia específica.
3. Se ajustan las velocidades de las ruedas para rodear el obstáculo.
4. La nueva trayectoria se registra y se grafica en tiempo real.

La máquina de estados usada es la siguiente:

![imagen](https://github.com/user-attachments/assets/18b670be-7f86-41f8-a9bd-19f433b98379)

---