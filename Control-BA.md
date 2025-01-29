![imagen](https://github.com/user-attachments/assets/8d9b9d0c-1452-4f6f-8d4d-f6c4efbe9a1f)

Este modelo nos permite establecer una velocidad constante a la entrada para las ruedas, y, mediante el subsistema controlador bucle abierto (ya explicado en el apartado de Subsistemas), podemos controlar el hardware del Piero para que las ruedas se muevan a esa velocidad. 
### Propósito:
Controla el robot mediante el subsistema `controladorBA`, que transforma una referencia de velocidad en señales PWM.

### Descripción:
- Utiliza referencias de velocidad (ejemplo: [-0.105, 0.105] m/s).
- Transforma las referencias en señales PWM utilizando el subsistema `controladorBA`.
- Simula el comportamiento del robot mediante `PieroHw`.

### Componentes clave:
- Subsistemas: `controladorBA` y `PieroHw`.

### Funcionamiento:
1. La referencia de velocidad se introduce al sistema.
2. Se genera el PWM necesario para que el robot alcance la velocidad deseada.
3. El comportamiento del robot es simulado.

![ControlBA Simulación](https://github.com/user-attachments/assets/ad7b8ab6-1369-4255-80d6-28b6dcd551a5)

[![Video](https://img.youtube.com/vi/DNIkqLlox_o/0.jpg)](https://youtube.com/shorts/DNIkqLlox_o)
