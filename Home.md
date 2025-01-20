# Introducción al Proyecto: Robot PIERO

## Propósito General del Proyecto
El robot **PIERO** es un proyecto diseñado para combinar tecnologías de hardware y software con el fin de crear un sistema móvil autónomo capaz de realizar tareas específicas. En su versión inicial, PIERO se especializa en el **esquive de obstáculos** mediante el uso de sensores de ultrasonido, actuadores y un controlador basado en la plataforma Arduino Mega 2560. 

Este proyecto busca integrar diferentes disciplinas, como electrónica, mecánica y programación, para demostrar cómo un sistema de bajo costo puede resolver problemas prácticos y representar una base sólida para futuras expansiones.

---

## Objetivos del Proyecto

### Objetivo General
Diseñar, construir y programar un robot móvil que pueda desplazarse de manera autónoma en un entorno con obstáculos, detectándolos y esquivándolos de manera eficiente.

### Objetivos Específicos
1. **Diseñar la estructura física del robot**:
   - Construir un chasis compacto y estable que soporte los componentes electrónicos y mecánicos.
   - Incorporar una configuración de movimiento basada en dos ruedas motrices traseras y una rueda loca delantera.

2. **Seleccionar e integrar los componentes electrónicos**:
   - Implementar sensores de ultrasonido US-016 para detectar obstáculos.
   - Utilizar un driver de motores L298N para controlar los motores DC.
   - Diseñar el sistema de alimentación con baterías 18650 y un porta baterías.
   - Incorporar un voltímetro para monitorizar el nivel de batería y un interruptor para encendido/apagado del sistema.

3. **Programar y controlar el robot**:
   - Utilizar MATLAB SIMULINK para diseñar y cargar los programas en la placa Arduino Mega 2560.
   - Desarrollar algoritmos que permitan interpretar las lecturas de los sensores y controlar los motores para esquivar los obstáculos de manera eficiente.

4. **Realizar pruebas y ajustes**:
   - Validar la funcionalidad del robot en diferentes entornos y realizar ajustes en el hardware y software según sea necesario.

---

## Motivación del Proyecto
El desarrollo del robot PIERO responde a la necesidad de crear sistemas inteligentes que puedan interactuar de manera autónoma con el entorno. Este proyecto representa una oportunidad para:

- Aplicar conocimientos teóricos en un entorno práctico.
- Aprender sobre integración de sensores, actuadores y plataformas de programación.
- Desarrollar habilidades en el uso de herramientas como MATLAB SIMULINK y Arduino.
- Sentar las bases para proyectos más complejos en robótica.

---

## Descripción General del Robot PIERO

### Características Principales
1. **Esquive de Obstáculos**:
   El robot utiliza sensores de ultrasonido US-016 que le permiten medir la distancia a los objetos cercanos y tomar decisiones para esquivarlos. Este sistema es la base de su capacidad autónoma.

2. **Movimiento Controlado**:
   PIERO cuenta con dos motores DC conectados a ruedas traseras y controlados por un driver L298N, lo que le permite realizar giros precisos y avanzar o retroceder según las necesidades del entorno.

3. **Alimentación Eléctrica**:
   El sistema se alimenta mediante tres baterías 18650 conectadas a un porta baterías, proporcionando una fuente de energía confiable y de larga duración.

4. **Monitorización y Control**:
   El robot incluye un interruptor para encender/apagar el sistema y un voltímetro para verificar el nivel de carga de las baterías, asegurando un funcionamiento seguro y eficiente.

5. **Integración con Arduino y MATLAB SIMULINK**:
   La programación del robot se realiza a través de MATLAB SIMULINK, permitiendo diseñar modelos de control avanzados que son cargados directamente en la placa Arduino Mega 2560.



# CMRSegIndiv
Aquí podrás encontrar el desarrollo semanal llevado a cabo para el funcionamiento del robor PIERO en la asignatura de Laboratorio de Robótica de la Universidad de Málaga. En este archivo README propio de GitHub encontrarás la planificación semanal establecida por Don Antonio José Muñoz Ramírez.
Nuestro objetivo consiste en construir un robot utilizando un Arduino Mega 2560 con la capacidad de salir de una habitación siguiendo una ruta específica.
Para lograr estos objetivos, utilizaremos dicha placa como controlador principal para coordinar los demás componentes. Para la programación, emplearemos el software de desarrollo Simulink, conocido por su programación sencilla e intuitiva, influenciada en gran medida por diagramas de bloques y diagramas de flujo de estados.

# Evolución del Proyecto

## Septiembre 2024

### Semanas introductorias
- [ ] Tarea 1: Composición de grupo
- [ ] Tarea 2: Perfil de GitHub individual y de grupo
- [ ] Tarea 3: Unión de GitHub y Matlab
- [ ] Tarea 4: Introducción con las primeras tareas:
  - [ ] 4.1 Instalar Simulink Package for Arduino.
  - [ ] 4.2 Creación de nuevo proyecto.


## Octubre 2024

### Semana 1:
- [ ] Tarea 1: Captura de pantalla de la ventana Branch en modo ALL donde al menos debe de aparecer una ramificación con el nombre de cada integrante del grupo con sus módulo aportados
- [ ] Tarea 2: Captura de pantalla del su sistema controlador 
- [ ] Tarea 3: Captura de pantalla del subsistema de señalización.
    
### Semana 2: 
- [ ] Tarea 1: Piero moviéndose en línea recta con poca desviación.
- [ ] Tarea 2: Piero cambiando de color en función de los sensores
- [ ] Tarea 3: Calibración de sensores, con varias medidas y su valor
- [ ] Tarea 4: Piero evitando paredes (en un rincón y cerca de la puerta).
      
## Noviembre 2024

## Diciembre 2024

### Semana 1:


### Semana 2: 

## Enero 2024

- [ ] Tarea 1: Correción de LEDs para evitar obstáculos.
- [ ] Tarea 2: Corrección bloque de encoders.
- [ ] Tarea 3: Obtención de la función de transferencia.
- [ ] Tarea 4: Implementación de bucle cerrado.
- [ ] Tarea 5: Seguimiento de trayectorias con persecución pura (Pure Pursuit)

### Presentación 9 de enero de 2025

# HARDWARE 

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

# Montaje del Robot PIERO

En esta sección se describirá el proceso paso a paso para ensamblar el robot PIERO. Este proceso incluye tanto la instalación de los componentes electrónicos como el montaje mecánico del chasis y las ruedas, especificando las conexiones detalladas de cada componente, incluyendo los puertos de la placa Arduino Mega 2560.

## Paso 1: Preparación del Chasis
1. Seleccione un chasis adecuado para alojar todos los componentes.
2. Asegúrese de que el chasis tenga suficiente espacio para:
   - Las baterías y el porta baterías.
   - La placa Arduino Mega 2560.
   - El driver L298N.
   - El interruptor y el voltímetro.
3. Coloque el chasis sobre una superficie plana y asegure una distribución equilibrada del peso.

## Paso 2: Instalación de las Ruedas y Motores
1. Fije las ruedas motrices traseras a los motores DC, asegurándose de que queden bien ajustadas.

![IMG-6126](https://github.com/user-attachments/assets/74e82881-b4db-4dc1-b2fd-0e8cf5c8853d)

![IMG-6133](https://github.com/user-attachments/assets/dd2ad054-e62b-4905-86ec-dd62645e2380)

2. Conecte los motores al chasis utilizando tornillos y soportes.

![IMG-6125](https://github.com/user-attachments/assets/6472ea7f-5fdf-49ff-8456-72916ae58eea)

3. Instale la rueda loca delantera en la parte frontal del chasis para proporcionar estabilidad.

![IMG-6127](https://github.com/user-attachments/assets/b985eb51-ea69-4db8-8251-93896a310ace)

## Paso 3: Montaje del Sistema de Alimentación
1. Coloque el porta baterías en una posición central del chasis.
2. Asegure las baterías 18650 dentro del porta baterías, respetando la polaridad indicada.
3. Conecte los cables del porta baterías a la entrada de alimentación del driver L298N (pines de "+12V" y "GND").

![IMG-6132](https://github.com/user-attachments/assets/46fc3e48-74c2-4f3b-8087-cedcc32d3ad1)

4. Conecte también los cables al voltímetro: el positivo al "+" del porta baterías y el negativo al "-".

![IMG-6136](https://github.com/user-attachments/assets/dafa6f29-9b96-4922-952b-db97327c1f11)

## Paso 4: Conexión de los Componentes Electrónicos
1. Instale la placa Arduino Mega 2560 en el chasis utilizando tornillos o soportes.

![IMG-6131](https://github.com/user-attachments/assets/93973581-8ada-4091-a8ea-b5c1f0f2faec)

### Conexión de los Sensores US-016:
   - Cada sensor debe conectarse de la siguiente manera:
     - VCC: Al pin de 5V de la placa Arduino.
     - GND: Al pin GND de la placa Arduino.
     - Trig: A un pin digital configurado en el esquemático (por ejemplo, D6 para el sensor 1, D7 para el sensor 2). En mi caso pin 5.
     - Echo: A otro pin digital (por ejemplo, D8 para el sensor 1, D9 para el sensor 2). EN mi caso pin 6.

### Conexión del Driver L298N:
   - Alimentación:
     - "+12V": Conectado al porta baterías.
     - "GND": Conectado al pin GND de la placa Arduino y al negativo del porta baterías.
     - "5V": Usar este pin para alimentar componentes adicionales si es necesario.
   - Control de motores:
     - IN1: Conectar al pin digital D10 del Arduino.
     - IN2: Conectar al pin digital D11 del Arduino.
     - IN3: Conectar al pin digital D12 del Arduino.
     - IN4: Conectar al pin digital D13 del Arduino.
   - Salidas a motores:
     - **OUT1 y OUT2:**
       - Conecte los cables de salida OUT1 y OUT2 a los terminales del primer motor (motor izquierdo).
       - Asegúrese de que la polaridad sea correcta para que el motor gire en la dirección esperada.
       - Si el motor gira en sentido contrario, intercambie los cables en los terminales del motor.
     - **OUT3 y OUT4:**
       - Conecte los cables de salida OUT3 y OUT4 a los terminales del segundo motor (motor derecho).
       - Verifique también la polaridad para asegurar la dirección correcta del giro del motor derecho.

### Conexión del Voltímetro:
   - El positivo del voltímetro al lado positivo del porta baterías.
   - El negativo al lado negativo del porta baterías.

## Paso 5: Instalación del Interruptor
1. Coloque el interruptor en un lugar accesible del chasis.
2. **Conexión del interruptor en serie:**
   - Ubique el cable positivo que sale del porta baterías hacia el driver L298N.
   - **Corte el cable positivo**: Use tijeras o pelacables para dividir el cable positivo en dos extremos separados.
   - **Prepare los extremos**: Pele los extremos del cable cortado para exponer una pequeña sección de los conductores.
   - **Conecte al interruptor**: 
     - Conecte un extremo del cable cortado (proveniente del porta baterías) al terminal de entrada del interruptor.
     - Conecte el otro extremo del cable cortado (que va hacia el driver L298N) al terminal de salida del interruptor.
   - **Asegúrese de que las conexiones sean seguras**, usando soldadura o conectores según sea necesario.
3. Verifique que el interruptor funcione correctamente: En posición apagada, no debe haber alimentación al driver L298N; en posición encendida, debe fluir corriente al sistema.

![IMG-6137](https://github.com/user-attachments/assets/6517516f-f426-48a2-819c-16c53e53dfb3)

![IMG-6135](https://github.com/user-attachments/assets/22a8a455-ef12-4b2f-97e2-7b48418b6e41)

Con estas instrucciones, el robot PIERO estará completamente ensamblado y listo para cargar el código desde MATLAB SIMULINK y realizar sus tareas programadas.


#Proyecto PIERO: Diagrama de Bloques en Simulink

Este documento detalla y explica cada uno de los subsistemas implementados en el proyecto del robot PIERO, utilizando MATLAB Simulink para el control y la simulación del sistema.

---

## **1. Subsistema: Control PID**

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

---

## **2. Subsistema: Matriz Cinemática Directa (MCD)**

![imagen](https://github.com/user-attachments/assets/e0a2d0eb-0cfb-44cb-b75e-7772d78bf51d)

### Descripción:
Convierte las velocidades de las ruedas individuales (vi, vd) en velocidades lineal y angular del robot (v, w).

### Componentes:
- **Entradas:**
  - Velocidad de cada rueda (vi y vd).
- **Salidas:**
  - Velocidad lineal (v) y angular (w).
- **Bloques principales:**
  - Multiplicación de una matriz predefinida por el vector de velocidades de las ruedas.

### Funcionamiento:
La matriz usada es:
```
[ 1/2   1/2  ]
[-1/d   1/d  ]
```
Donde:
- d es la distancia entre las ruedas.
Esta matriz transforma las velocidades de las ruedas en velocidades del robot.

---

## **3. Subsistema: Matriz Cinemática Inversa (MCI)**

![imagen](https://github.com/user-attachments/assets/5b135cc2-aeff-4da7-b73f-cd8c97672386)

### Descripción:
Convierte las velocidades del robot (v, w) en velocidades de las ruedas (vi, vd).

### Componentes:
- **Entradas:**
  - Velocidad lineal (v).
  - Velocidad angular (w).
- **Salidas:**
  - Velocidad de cada rueda (vi y vd).
- **Bloques principales:**
  - Multiplicación de una matriz predefinida por el vector [v, w].

### Funcionamiento:
La matriz usada es:
```
[  1   -d/2 ]
[  1    d/2 ]
```
Donde:
- d es la distancia entre las ruedas.

---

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

---

## **5. Subsistema: Modelo Dinámico del Robot (PieroModel)**

![imagen](https://github.com/user-attachments/assets/94a68323-5a0f-40b2-9626-2dee6ed34476)

### Descripción:
Simula el comportamiento dinámico del robot basado en las funciones de transferencia de los motores.

### Componentes:
- **Entradas:**
  - Señales PWM para los motores.
- **Salidas:**
  - Velocidad de las ruedas (en m/s).
- **Bloques principales:**
  - Constantes de transferencia para cada motor (Tf_izq y Tf_dcha).

### Funcionamiento:
Las constantes de transferencia modelan la relación entre el PWM de entrada y la velocidad de salida de los motores.

---

## **6. Subsistema: Controlador Básico (controladorBA)**

![imagen](https://github.com/user-attachments/assets/54396aef-f750-4566-b753-8b102b876675)

### Descripción:
Transforma la velocidad deseada en valores PWM utilizando tablas de búsqueda (lookup tables).

### Componentes:
- **Entradas:**
  - Velocidad deseada (m/s).
- **Salidas:**
  - Señales PWM para cada motor.
- **Bloques principales:**
  - Tablas de búsqueda (1-D Lookup Table).

### Funcionamiento:
Las tablas convierten directamente la velocidad deseada en el valor PWM necesario para alcanzarla.

---

## **7. Subsistema: Encoders y Cálculo de Distancia (encoders_distancia)**

![imagen](https://github.com/user-attachments/assets/d524c1ed-796a-4be1-8c1c-5efed12707fa)

### Descripción:
Convierte las señales de los encoders en una medida de distancia recorrida por cada rueda.

### Componentes:
- **Entradas:**
  - Ticks de los encoders (señales digitales).
- **Salidas:**
  - Distancia recorrida (en metros).
- **Bloques principales:**
  - Conversiones basadas en la circunferencia de las ruedas y la resolución del encoder.

### Funcionamiento:
1. Los ticks de los encoders se convierten en distancia usando la fórmula:
   ```
   Distancia = Ticks * (2 * π * Radio de la rueda) / Resolución del encoder
   ```
2. Esta distancia se utiliza posteriormente para calcular la velocidad y la odometría.

---

## **8. Subsistema: Encoders y Velocidad (encoders_velocidad)**

![imagen](https://github.com/user-attachments/assets/59ad2083-6ba2-4ecc-a8a0-8f8d09f14b08)

### Descripción:
Con este subsistema calculo la velocidad de cada rueda a partir de las señales de los encoders.

### Componentes:
- **Entradas:**
  - Señales de los encoders para las ruedas izquierda y derecha.
- **Salidas:**
  - Velocidad de cada rueda (en m/s).
- **Bloques principales:**
  - Multiplicador para convertir ticks en metros.
  - Diferenciador para calcular velocidad.

### Funcionamiento:
1. Los ticks de los encoders se convierten en distancia recorrida.
2. Posteriormente, derivo estas distancias para obtener la velocidad de cada rueda.

---

## **9. Subsistema: LEDs**

![imagen](https://github.com/user-attachments/assets/0005f27e-6fcf-448b-a414-0655a24b44b7)

### Descripción:
Este subsistema controla el encendido y apagado de LEDs según ciertas condiciones.

### Componentes:
- **Entradas:**
  - Señales de control.
- **Salidas:**
  - Estados de los LEDs (encendido/apagado).
- **Bloques principales:**
  - Operadores lógicos.
  - Pines digitales del Arduino.

### Funcionamiento:
1. Uso operadores lógicos para determinar el estado de los LEDs.
2. Los pines digitales del Arduino controlan directamente los LEDs conectados.

---

## **10. Subsistema: Motores**

![imagen](https://github.com/user-attachments/assets/f1a98eeb-8cfa-4119-849a-a5adada8f1a1)

### Descripción:
Este subsistema es el encargado de controlar la dirección y la velocidad de los motores del robot, permitiéndome manejar el movimiento de manera precisa.

### Componentes:
- **Entradas:**
  - Señales PWM (de -255 a +255) que indican la potencia y dirección de rotación.
- **Salidas:**
  - Control de los motores izquierdo y derecho (pines de dirección y habilitación).

### Funcionamiento:
1. Los valores PWM entrantes determinan la dirección y la intensidad de rotación de los motores.
2. Utilizo pines digitales del Arduino para enviar las señales adecuadas al driver de motores:
   - Señales de habilitación (`Enable`) activan los motores.
   - Pines de dirección (`IN1`, `IN2`, `IN3`, `IN4`) controlan la rotación hacia adelante o atrás.
3. El sistema incluye lógica para manejar frenado y dirección neutral cuando PWM es cero.

---

## **11. Subsistema: Sensores**

![imagen](https://github.com/user-attachments/assets/35af8e5f-eac9-49fc-9351-d3e6ffb9edc0)

### Descripción:
Con este subsistema leo los datos de los sensores analógicos para detectar obstáculos y tomar decisiones de navegación.

### Componentes:
- **Entradas:**
  - Lecturas de los sensores ultrasónicos conectados a pines analógicos (A8 y A9).
- **Salidas:**
  - Distancias en centímetros calculadas a partir de las señales analógicas.

### Funcionamiento:
1. Las señales analógicas se procesan con una conversión lineal basada en el rango del sensor:
   - Fórmula utilizada: `(2 * 100) / 1024`, donde 1024 es la resolución del ADC.
2. Los datos de los sensores se combinan para identificar la posición y distancia de los obstáculos.
3. Utilizo esta información en tiempo real para ajustar el movimiento del robot y evitar colisiones.

---

Con esto, completo la descripción de los subsistemas del proyecto PIERO en Simulink, asegurándome de detallar cómo cada componente contribuye al control y la funcionalidad del robot en su totalidad.

#Proyecto PIERO: Modelos en Simulink

Este documento describe y explica los diferentes modelos que he implementado en Simulink para el robot PIERO. Cada modelo utiliza los subsistemas previamente descritos y cumple con un propósito específico dentro del control, navegación y simulación del robot.

---

## **1. Modelo: Baldosas4100cm**

![imagen](https://github.com/user-attachments/assets/dabdbcb6-a872-44ad-bda0-dae2ee7f1bee)

### Propósito:
Este modelo permite que el robot recorra una distancia de 4,1 metros, lo que corresponde a 10 baldosas de 41 cm cada una.

### Descripción:
- Se utiliza el subsistema `encoders_distancia` para medir la distancia recorrida.
- Compara la distancia medida con el objetivo (4,1 metros).
- Al alcanzar la distancia deseada, el modelo detiene los motores utilizando el subsistema `motores`.

### Componentes clave:
- Comparador de distancia (> 4.1).
- Subsistemas: `encoders_distancia` y `motores`.

### Funcionamiento:
1. El robot comienza a moverse.
2. La distancia recorrida se mide continuamente.
3. Cuando la distancia supera los 4,1 metros, los motores se detienen.

---

## **2. Modelo: ControlBA**

![imagen](https://github.com/user-attachments/assets/8d9b9d0c-1452-4f6f-8d4d-f6c4efbe9a1f)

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

---

## **3. Modelo: ControlBC**

![imagen](https://github.com/user-attachments/assets/2a5a53a0-06c7-4c87-82e5-37ccffd2e7eb)

### Propósito:
Implementa un control PID básico utilizando el subsistema `BCcontroler` para ajustar la velocidad del robot.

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

---

## **4. Modelo: ControlServo**

![imagen](https://github.com/user-attachments/assets/1d864a3e-f160-4880-9f99-5a8901bc52f4)

### Propósito:
Controla el movimiento de un servo motor conectado al Arduino.

### Descripción:
- Envía un ángulo deseado (ejemplo: 90 grados) al servo.
- Utiliza el bloque `Servo Write` para enviar el comando.

### Componentes clave:
- Entrada de ángulo (90 grados).
- Bloque Arduino `Servo Write`.

### Funcionamiento:
1. Se introduce el ángulo deseado.
2. El comando se envía al servo motor.
3. El servo motor se posiciona en el ángulo especificado.

---

## **5. Modelo: ControlVehículo**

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

---

## **6. Modelo: EvitaParedes**

![imagen](https://github.com/user-attachments/assets/dd608995-1b76-4c5b-a967-6235e5784ebf)

### Propósito:
Permite al robot detectar y evitar paredes utilizando sensores de proximidad.

### Descripción:
- Utiliza el subsistema `sensores` para medir distancias.
- Enciende LEDs de advertencia mediante el subsistema `leds`.
- Ajusta el movimiento de los motores para evitar colisiones.

### Componentes clave:
- Subsistemas: `sensores`, `leds`, `motores`.

### Funcionamiento:
1. Los sensores detectan la proximidad de una pared.
2. Los LEDs indican una advertencia.
3. El controlador ajusta las señales a los motores para evitar la colisión.
---

## **7. Modelo: PulsoMotores**

![imagen](https://github.com/user-attachments/assets/398ecabf-b877-4bf5-921d-159a2a809d45)

### Propósito:
Simula un escenario donde los motores reciben pulsos de velocidad predefinidos.

### Descripción:
- Utiliza una señal de entrada predefinida (`EscenarioRampa`).
- Genera pulsos para los motores.
- Mide la respuesta de los motores.

### Componentes clave:
- Subsistema: `PieroHw`.
- Escenario predefinido.

### Funcionamiento:
1. Se envía un pulso de señal al motor.
2. Se mide la velocidad de respuesta del motor.
3. Los resultados se visualizan.

---

## **8. Modelo: RampaMotores**

![imagen](https://github.com/user-attachments/assets/de709838-29d1-417e-a480-48f16d763e8d)

### Propósito:
Simula un escenario donde los motores reciben una rampa de velocidad.

### Descripción:
- Genera una rampa de PWM.
- Observa el comportamiento del robot mediante `PieroHw`.

### Componentes clave:
- Subsistema: `PieroHw`.

### Funcionamiento:
1. Se introduce una rampa de PWM al motor.
2. La velocidad resultante del robot se mide y visualiza.

---

## **9. Modelo: TrayectoriaObstáculos**

![imagen](https://github.com/user-attachments/assets/31536d4a-c59c-4a74-bd94-f5cf685a96e8)

### Propósito:
Permite al robot seguir una trayectoria predeterminada mientras evita obstáculos detectados en su camino.

### Descripción:
Este modelo combina las capacidades de navegación y detección de obstáculos. Los sensores del robot detectan objetos cercanos, y el sistema ajusta dinámicamente la trayectoria para esquivarlos mientras registra la odometría. Este modelo es clave para ambientes no estructurados.

### Componentes clave:
- Subsistemas: `sensores`, `MCI`, `MCD`, `Odómetria`.
- Bloques de decisión para ajustar velocidades.

### Funcionamiento:
1. El robot sigue una trayectoria definida por puntos.
2. Los sensores detectan obstáculos a una distancia específica.
3. Se ajustan las velocidades de las ruedas para rodear el obstáculo.
4. La nueva trayectoria se registra y se grafica en tiempo real.

La máquina de estados usada es la siguiente:

![imagen](https://github.com/user-attachments/assets/18b670be-7f86-41f8-a9bd-19f433b98379)

---

## **10. Modelo: TrayectoriaPurePursuit**

![imagen](https://github.com/user-attachments/assets/68ccf9d7-3880-4d47-8a13-f2a9f7432b0f)

### Propósito:
El objetivo de este modelo es implementar el algoritmo Pure Pursuit para permitir que el robot siga una serie de puntos predefinidos en un espacio bidimensional.

### Descripción:
- El bloque de puntos de referencia ("Waypoints") define las posiciones deseadas para el robot.
- El algoritmo Pure Pursuit calcula las velocidades lineales y angulares necesarias para que el robot alcance los puntos de referencia de manera suave.
- La cinemática inversa (`MCI`) traduce las velocidades calculadas en comandos para las ruedas individuales.
- La cinemática directa (`MCD`) permite monitorear el movimiento del robot y calcular su posición mediante el subsistema de odometría.

### Funcionamiento:
1. El algoritmo Pure Pursuit toma como entrada la posición actual del robot y los puntos deseados.
2. Calcula las velocidades necesarias para minimizar el error entre la posición actual y el objetivo inmediato.
3. La posición y trayectoria del robot se grafican en el bloque `XY Graph` para visualización.

### Componentes clave:
- Bloques: `Waypoints`, `MCI`, `PieroControladoV`, `MCD`, `Odometría`.
- Salida visual: Gráfico XY.

También hay un modelo con el mismo objetivo al descrito pero usando una función de Matlab. Adjunto foto:

![imagen](https://github.com/user-attachments/assets/fddd392e-ebbe-48da-a82d-d49f6f8c6fa0)
 
---

## **12. Modelo: Trayectoria StateFlow**

![imagen](https://github.com/user-attachments/assets/6ada9e4d-227a-4e70-bf7e-1f72f3444f0b)

### Propósito:
Permite al robot seguir una trayectoria compleja definida por estados y transiciones, utilizando un enfoque basado en diagramas StateFlow.

### Descripción:
- El bloque `Clase` define estados específicos para el robot, como avanzar, girar o detenerse.
- Cada estado se asocia con velocidades lineales y angulares calculadas mediante los subsistemas `MCI` y `MCD`.
- La odometría registra la posición y orientación del robot para ajustar su movimiento.

### Funcionamiento:
1. El robot comienza en un estado inicial, por ejemplo, "Avanzar".
2. Cuando se cumplen condiciones predefinidas, como alcanzar una coordenada específica, se realiza la transición al siguiente estado.
3. El movimiento y la posición se visualizan en tiempo real.

### Componentes clave:
- Subsistemas: `StateFlow`, `MCI`, `PieroControladoV`, `MCD`, `Odometría`.
- Salida: Gráfico XY y orientación.

La máquina de estados está vinculada con las dimensiones de nuestro laboratorio, y es la siguiente: 

![imagen](https://github.com/user-attachments/assets/e5fdbef3-0090-42eb-9ca5-5eea8a6f83fd)
---

## **13. Modelo: Trayectoria StateFlowO**

![imagen](https://github.com/user-attachments/assets/3a65a681-6124-4fe3-be7f-3555cf9fef7f)

### Propósito:
Controlar la orientación del robot mientras sigue una trayectoria mediante un controlador PID integrado con StateFlow.

### Descripción:
- Este modelo introduce un controlador PID adicional para ajustar la orientación angular del robot en cada punto de la trayectoria.
- Utiliza `StateFlow` para gestionar transiciones entre diferentes comportamientos del robot, como avanzar o girar.
- El subsistema `Odometría` monitorea continuamente la posición y orientación.

### Funcionamiento:
1. La orientación actual se compara con la deseada.
2. El controlador PID ajusta las velocidades angulares para corregir desviaciones.
3. El robot sigue la trayectoria y ajusta su orientación en tiempo real.

### Componentes clave:
- Subsistemas: `PID`, `StateFlow`, `MCI`, `PieroControladoV`, `MCD`, `Odometría`.
- Salida visual: Gráfico XY y orientación angular.

---

## **14. Modelo: TrayectoriaVW**

![imagen](https://github.com/user-attachments/assets/64c2bd2f-189c-4c79-b3f5-12785e0f29b6)

### Propósito:
Simula el seguimiento de una trayectoria utilizando un parámetro de velocidad lineal (v) y velocidad angular (w) como entrada.

### Descripción:
- El bloque `Salida1` genera una señal de referencia para las velocidades lineales y angulares.
- Los subsistemas `MCI` y `MCD` convierten estas velocidades en comandos para las ruedas del robot.
- La odometría permite visualizar el movimiento del robot y su trayectoria.

### Funcionamiento:
1. Las velocidades lineales y angulares se introducen como referencias.
2. Los comandos se traducen en movimientos de las ruedas.
3. La posición y orientación del robot se actualizan y grafican.

### Componentes clave:
- Bloques: `Salida1`, `MCI`, `MCD`, `Odometría`.
- Salida visual: Gráfico XY.


Como conclusión cabe destacar que durante la realización completa del PIERO, cada integrante que lo realice aprenderá en gran medida debido a que está vinculado a un mundo repleto de sabiduría y curiosidad. Ha sido un honor realizar este proyecto. Muchas gracias por la experiencia.



README:

# Documentación de Tareas

A continuación se detallan las tareas a documentar en el proyecto, junto con el grado de consecución grupal y la experiencia personal individual:

1. [Estudio de la plataforma robótica móvil PIERO, I/O y navegación reactiva básica en Simulink sobre Arduino]
   - **Nota Grupal:** 10

2. [Lectura de los codificadores y funciones de programación de bajo nivel en Simulink (sfunction)]
   - **Nota Grupal:** 8.5

3. [Identificación y simulación de los sistemas motor, comunicaciones serie y generador de señales en Simulink]
   - **Nota Grupal:** 8

4. [Ajuste de los controladores de velocidad de PIERO]
   - **Nota Grupal:** 8

5. [Modelado cinemático con control de orientación]
   - **Nota Grupal:** 6

6. [Control de trayectorias con señales de relés y diagramas de estados]
   - **Nota Grupal:** 7

7. [Seguimiento de trayectorias con persecución pura y programación con mfunction]
   - **Nota Grupal:** 3.5

8. [Seguimiento de trayectorias de aceleración limitada con evitación de obstáculos]
   - **Nota grupal Grupal:** 4

9. [Elementos adicionales realizados (Proyecto opcional puntúa de 0 a 2 puntos globales)]
   - **Nota grupal Grupal:** x (no realizado)
