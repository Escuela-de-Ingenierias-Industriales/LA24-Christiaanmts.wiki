![imagen](https://github.com/user-attachments/assets/116a8cd4-2ae3-4717-a622-f8210661da87)

### Propósito:
Simula un escenario donde los motores reciben una rampa de velocidad.

### Descripción:
- Genera una rampa de PWM.
![RampaMotores Gráfico](https://github.com/user-attachments/assets/dfe2a9b5-26c4-4d41-8dcf-735ed98d018b)
En el Scope lo vemos así:
![imagen](https://github.com/user-attachments/assets/8ff5c05f-a752-43bd-a1b2-84ebd193eb71)

Si analizamos los datos V_Pwm, veremos los valores de velocidad obtenidos por los encoders según el valor PWM de la entrada. En la siguiente imagen podemos ver cómo sería la evolución de estos datos: 

![imagen](https://github.com/user-attachments/assets/65a41c15-29ce-4e22-84c2-62b6fcd1a110)

Con estos datos, podemos construir el modelo de control en Bucle Abierto (control BA en la wiki).
- Observa el comportamiento del robot mediante `PieroHw`.

### Componentes clave:
- Subsistema: `PieroHw`.

### Funcionamiento:
1. Se introduce una rampa de PWM al motor.
2. La velocidad resultante del robot se mide y visualiza.
![RampaMotores Simulación](https://github.com/user-attachments/assets/15f7a748-4cf7-4e00-a082-ea50854ec270)

[![Video](https://img.youtube.com/vi/IFoFYAEa89I/0.jpg)](https://youtube.com/shorts/IFoFYAEa89I)
