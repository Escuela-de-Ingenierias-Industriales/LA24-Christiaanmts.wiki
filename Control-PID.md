![imagen](https://github.com/user-attachments/assets/10eb693e-d259-4073-b1e2-b711b5506216)

### Descripción:
Este subsistema implementa dos controladores PID (uno para cada motor) que ajustan la velocidad del robot en función de una referencia de velocidad lineal.

![imagen](https://github.com/user-attachments/assets/c1537eaf-f045-4000-9d91-873e9610a1f4)

### Componentes:
- **Entradas:**
  - Velocidad deseada (en m/s).
- **Salidas:**
  - Señal PWM para cada motor, en el rango de -255 a +255.
- **Bloques principales:**
  - Dos controladores PID (uno para el motor izquierdo y otro para el derecho).
  - Sumadores para calcular el error.

### Funcionamiento:
1. La velocidad deseada es comparada con la velocidad actual de cada motor (en el modelo ControlBC, explicado posteriormente).
2. El error se procesa a través de los controladores PID, generando la señal PWM necesaria para ajustar la velocidad (en el modelo Piero, explicado posteriormente).
