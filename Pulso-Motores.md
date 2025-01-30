![imagen](https://github.com/user-attachments/assets/e1a10aa4-c0d4-47b7-a45f-f43aa0d1e35b)

### Propósito:
Simula un escenario donde los motores reciben pulsos de velocidad predefinidos.

### Descripción:
- Utiliza una señal de entrada predefinida (`EscenarioRampa`).
![PulsoMotores Gráfico](https://github.com/user-attachments/assets/23283f07-85c9-4901-99d6-a104e36cedc6)
En el Scope la vemos así: 

![imagen](https://github.com/user-attachments/assets/db987dad-7378-42c6-8dc8-55a45bef1843)

En este caso, recibiremos datos de velocidad para 140 y -140 PWM. El resultado es una tabla tal que así:

![imagen](https://github.com/user-attachments/assets/1ac97bc9-bba7-49c1-8353-a7c45fe80db5)

Para crear las funciones de transferencia usaremos la herramienta system identification de Matlab. En primer lugar importaremos los valores obtenidos para cada rueda dentro de la herramienta como puede verse a continuación:

![Imagen4](https://github.com/user-attachments/assets/0837ac69-4454-47ca-9da3-39e6df1f5e7d)

Una vez importadas, analizaremos su evolución en el tiempo para verificar que esté todo correcto:

![Imagen2](https://github.com/user-attachments/assets/1b3bdef2-0458-4cd1-a8ed-7544ead3b274)

Comenzaremos a estimar las funciones de transferencia para la rueda izquierda. Usaremos Estimate --> Transfer Function Models. La primera función de transferencia tendrá 2 polos y un cero, obteniendo la siguiente estimación:

 
![imagen](https://github.com/user-attachments/assets/86253e27-c5d3-4659-b634-fe5ff8e8e9bc)

La siguiente función de transferencia tendrá 2 polos y ningún cero, obteniéndose la siguiente estimación:

![imagen](https://github.com/user-attachments/assets/ac3a5624-b4a5-403a-b48b-ec73cf64addb)

Por último crearé una función de transferencia de un polo y ningún cero, cuya estimación es:

![imagen](https://github.com/user-attachments/assets/582ffd28-c6cd-43c6-9961-245233135c11)

Para la elección de la función de transferencia con la que me voy a quedar, analizo la salida con cada función:

![imagen](https://github.com/user-attachments/assets/36c29cee-051c-4328-9da5-4d97aac383bd)

Si hacemos zoom en las zonas de subida y de bajada, podremos determinar con qué función quedarnos. Teniendo en cuenta que esta función de transferencia será parte de un sistema mayor, la mejor idea es no incluir ceros ya que el sistema de por sí los irá incluyendo. Además, la respuesta es mejor con 2 polos que con uno, por lo que la función de transferencia utilizada será la que tiene 2 polos y ningún cero.

Para la rueda derecha se procede de manera análoga, obteniendo el siguiente modelo de salida:

![imagen](https://github.com/user-attachments/assets/915b702f-58d8-4676-8667-2a1d8fb137d1)

Razonando de la misma manera que con la rueda izquierda, podemos concluir que la mejor función de transferencia es la que tiene 2 polos y ningún cero. El siguiente paso será pasar estas funciones de transferencia al modelo de Simulink
- Genera pulsos para los motores.
- Mide la respuesta de los motores.

### Componentes clave:
- Subsistema: `PieroHw`.
- Escenario predefinido.

### Funcionamiento:
1. Se envía un pulso de señal al motor.
2. Se mide la velocidad de respuesta del motor.
3. Los resultados se visualizan.
![PulsoMotores Simulación](https://github.com/user-attachments/assets/ed0c0334-95f8-4155-be1e-5139dd552dfd)

[![Video](https://img.youtube.com/vi/bltgl24aANg/0.jpg)](https://youtube.com/shorts/bltgl24aANg)
