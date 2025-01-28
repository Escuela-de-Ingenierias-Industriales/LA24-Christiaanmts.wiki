![imagen](https://github.com/user-attachments/assets/2a5a53a0-06c7-4c87-82e5-37ccffd2e7eb)

### Propósito:
Implementa un control PID básico utilizando el subsistema `BCcontroler` para ajustar la velocidad del robot. Para ello haremos uso de la herramienta PID Tunner para conseguir los parámetros de cada PID obteniendo el siguiente resultado para la rueda izquierda y derecha respectivamente: 
![imagen](https://github.com/user-attachments/assets/266f5c98-c2f0-43ed-b943-1506616f24f4)
![imagen](https://github.com/user-attachments/assets/49e0c5ec-5861-42f1-9221-9c6bcd097620)
COn estos PIDs construimos el subsitema BCController (ya explicado en la pestaña subsistemas) de la siguiente forma:
![imagen](https://github.com/user-attachments/assets/4cc224b4-a91f-4126-ac54-3a9e9f61189f)
Y a partir de este subsistema, ya llevamos a cabo la creación del control BC.

### Descripción:
- Ajusta la velocidad en base a una referencia.
- Utiliza el subsistema `BCcontroler` para calcular el PWM.
- Simula el movimiento con el subsistema `Piero`.

### Componentes clave:
- Subsistemas: `BCcontroler` y `Piero`.

### Funcionamiento:
1. La referencia de velocidad se compara con la velocidad actual.
2. El controlador PID ajusta el PWM.
3. El robot alcanza la velocidad deseada y se simula el comportamiento.

![imagen](https://github.com/user-attachments/assets/c5a31a3e-2be1-447e-9e88-fd38447257d0)
En nuestro Scope obtendremos la siguiente salida: 
![imagen](https://github.com/user-attachments/assets/3450058b-f675-48a7-a5b7-22ef1754f6a7)
Podemos ver que el sistema alcanza la velocidad deseada rápidamente. 
Por último añado un vídeo del funcionamiento del control BC. Lo adjunto:
[![Video](https://img.youtube.com/vi/twZJw6hfX4I/0.jpg)](https://youtube.com/shorts/twZJw6hfX4I)
