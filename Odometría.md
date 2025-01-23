## **4. Subsistema: Odometría**

![imagen](https://github.com/user-attachments/assets/e6ecea1c-f771-45cc-810e-57376a7a6f40)


### Descripción:
Calcula la posición y orientación del robot (x, y, θ) utilizando las velocidades lineal y angular del robot (v, w).

### Componentes:
- **Entradas:**
  - Velocidad lineal (v).
  - Velocidad angular (w).
- **Salidas:**
  - Posición (x, y).
  - Orientación (θ).
- **Bloques principales:**
  - Funciones trigonométricas (coseno y seno).
  - Integradores.

### Funcionamiento:
1. Se calculan las derivadas de las coordenadas x e y usando las velocidades y la orientación actual.
2. Las derivadas se integran para obtener la posición actual.
3. La orientación (θ) también se integra para obtener el ángulo actual del robot.