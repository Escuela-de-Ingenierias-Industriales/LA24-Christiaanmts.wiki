En esta sección, se describirán los principales componentes electrónicos y mecánicos utilizados en la construcción del robot PIERO. Cada componente cumple un papel esencial en el funcionamiento del robot, y su selección se realizó teniendo en cuenta la funcionalidad, la disponibilidad y el costo.

## 1. **Placa Controladora: Arduino Mega 2560**
La placa Arduino Mega 2560 es el cerebro del robot PIERO. Esta placa permite la programación y el control de los diferentes componentes conectados a ella. 

![imagen](https://github.com/user-attachments/assets/f732a4bf-4b43-45cc-9987-2c4e4aa32a7c)

### Características:
- Microcontrolador: ATmega2560.
- Voltaje de operación: 5V.
- 54 pines digitales de entrada/salida (15 PWM).
- 16 entradas analógicas.
- Conexión USB para programación.

### Funciones en el Robot:
- Procesa las señales de los sensores US-016.
- Envía comandos al driver de motores L298N para controlar el movimiento.
- Permite cargar programas desarrollados en MATLAB SIMULINK.

### Conexiones:
- Pines digitales D2, D3 y D4: Conectados a los sensores de ultrasonido US-016.
- Pines digitales D8 y D9: Control de dirección del motor izquierdo mediante el L298N.
- Pines digitales D10 y D11: Control de dirección del motor derecho mediante el L298N.
- Pines PWM D5 y D6: Control de velocidad de los motores a través del L298N.
- Entrada de 5V y GND: Alimentación directa desde el regulador del L298N.

## 2. **Sensores de Ultrasonido: US-016**
Estos sensores son esenciales para la detección de obstáculos. Funcionan emitiendo un pulso ultrasónico y midiendo el tiempo que tarda en regresar después de rebotar en un obstáculo.

![imagen](https://github.com/user-attachments/assets/a2b2c804-4786-4357-bc1f-d967c156eac9)

### Características:
- Rango de detección: 2 cm a 4 m.
- Precisión: +/- 0.3 cm.
- Alimentación: 5V.

### Funciones en el Robot:
- Detectan la distancia de los objetos en su trayectoria.
- Envían datos al Arduino para tomar decisiones de movimiento.

### Conexiones:
- Pin VCC: Conectado al pin de 5V del Arduino.
- Pin GND: Conectado al GND del Arduino.
- Pin TRIG: Conectado al pin D2 del Arduino.
- Pin ECHO: Conectado al pin D3 del Arduino.

## 3. **Driver de Motores: L298N**
El driver L298N permite controlar los motores de corriente directa del robot PIERO. Su función principal es regular el flujo de corriente hacia los motores, permitiendo controlar tanto la velocidad como la dirección de rotación.

![imagen](https://github.com/user-attachments/assets/eeb1e2f8-db05-410e-9656-a745429b04ef)

### Características:
- Voltaje de entrada: 5V a 35V.
- Corriente de salida: Hasta 2A por canal.
- Dos canales independientes para controlar dos motores.

### Funciones en el Robot:
- Permite al Arduino controlar la dirección de los motores.
- Regula la velocidad de las ruedas traseras mediante señales PWM.

### Conexiones:
- Entrada de alimentación: Conectada al porta baterías (11.1V).
- Salidas OUT1 y OUT2: Conectadas al motor izquierdo.
- Salidas OUT3 y OUT4: Conectadas al motor derecho.
- Pines de control IN1 e IN2: Conectados a los pines D8 y D9 del Arduino.
- Pines de control IN3 e IN4: Conectados a los pines D10 y D11 del Arduino.
- Pines ENA y ENB: Conectados a los pines PWM D5 y D6 del Arduino.

## 4. **Baterías 18650 y Porta Baterías**
Las baterías 18650 son una fuente de energía confiable y recargable que proporciona el voltaje necesario para alimentar tanto la placa Arduino como los motores y sensores.

![imagen](https://github.com/user-attachments/assets/4e17118c-f71e-446d-9ed7-ca0e7c481c6b)

![imagen](https://github.com/user-attachments/assets/163c4eb1-0b6c-46ad-aa3a-a7511be9417e)

### Características:
- Capacidad típica: 2200 mAh a 3500 mAh.
- Voltaje nominal: 3.7V por celda.
- Disposición: Tres baterías en serie para alcanzar un voltaje total de 11.1V.

### Funciones en el Robot:
- Alimentan el sistema completo, incluyendo motores, sensores y la placa Arduino.
- Proporcionan energía constante para un funcionamiento continuo.

### Conexiones:
- Terminal positivo del porta baterías: Conectado a la entrada de alimentación del L298N.
- Terminal negativo del porta baterías: Conectado al GND del L298N.

## 5. **Voltímetro y Sistema de Conexión**
El voltímetro es un componente adicional que permite monitorear en tiempo real el nivel de carga de las baterías, asegurando que el robot opere dentro de los límites seguros de energía.

![imagen](https://github.com/user-attachments/assets/0f88c5f6-9bab-4a9b-b108-46659d3a24dc)

### Características:
- Rango de medición: 0V a 30V.
- Conexión sencilla mediante cables DuPont.

### Funciones en el Robot:
- Muestra el estado de la batería en todo momento.
- Ayuda a prevenir fallos por batería baja.

### Conexiones:
- Terminal positivo: Conectado al terminal positivo del porta baterías.
- Terminal negativo: Conectado al terminal negativo del porta baterías.

Con esta descripción detallada de los componentes, se establece una visión clara de los elementos fundamentales que conforman el robot PIERO y su funcionamiento. El siguiente paso será documentar el ensamblaje y la programación del robot.