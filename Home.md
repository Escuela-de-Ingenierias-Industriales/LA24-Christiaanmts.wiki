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

En esta sección, proporcionaremos una descripción de los componentes clave del robot PIERO.

### Placa de Desarrollo

En el núcleo esencial del sistema se encuentra la placa de desarrollo ARDUINO MEGA2560. Esta placa, en conjunto con el software Arduino IDE, posibilita una reprogramación sencilla y eficaz en tiempo real, lo cual es ideal para el desarrollo de prototipos.

La estructura externa de la placa incluye las siguientes entradas y salidas (pines):

- **Pines Digitales (PWM):** 1-13
- **Pines Digitales:** 23-52
- **Pines Analógicos:** A0-A15
- **Pines de Alimentación:** 8
- **Pin de Alimentación:** 5V+

Además, se destacan bloques y funcionalidades específicas.

Habiendo presentado una visión general de los recursos disponibles en la placa, a continuación, describiremos el cableado y la funcionalidad, proporcionando detalles sobre la conexión de cada componente para asegurar un montaje correcto.


**Configuración del Componente RGB y Baterías**

A continuación, detallaremos la configuración del LED RGB y las baterías del robot PIERO en el entorno de Arduino.

### LED RGB

El LED RGB, modelo: "LedModel", se conecta directamente a los pines específicos del Arduino para la gestión de colores. La conexión se realiza en los siguientes pines de salidas digitales:

- Pin 49 (Azul)
- Pin 51 (Rojo)
- Pin 53 (Verde)

Además, es esencial conectar un pin de tierra o GND para completar el circuito.

### Baterías

La alimentación del robot y sus componentes se logra mediante tres baterías en serie con modelo LGABD11865. Estas baterías están alojadas en una carcasa con dos salidas clave:

- GND (Negro): Conectado a tierra para cerrar el circuito.
- VCC (Rojo): Conectado a un interruptor (Switch 2) para el control de encendido y apagado.

Es importante tener en cuenta que estas baterías deben mantener un voltaje superior a 11 V para garantizar un rendimiento óptimo y una vida útil prolongada.

### Voltímetro

Utilizamos un voltímetro sencillo compuesto por tres unidades de 7-Segmentos, modelo QH-DC028-AB-C. La conexión se establece de la siguiente manera:

- Salida a GND (Negra).
- Entrada conectada al Switch (1) (Roja).
- Conexión adicional al driver de potencia a 12V.

El voltímetro tiene dos funciones controladas por un interruptor. Al ser accionado hacia abajo, muestra el voltaje actual en las baterías. Al ser accionado hacia arriba, muestra el voltaje en la placa Arduino.

### Switch

El interruptor utilizado es un "6a 125v On-off-on 3 Pines", cuenta con tres polos de conexión etiquetados como (1, 2, 3). Dos de ellos están destinados a estados diferentes, mientras que el tercero se conecta a tierra. Es crucial no conectar a tierra el polo designado, ya que podría provocar un cortocircuito en el montaje. La asignación de funciones se realiza de la siguiente manera:

- Polo (1): Conectado al voltímetro y al driver de potencia a 12V.
- Polo (2): Asociado a las funciones del voltímetro (abajo o arriba).
- Polo (3): Conexión a tierra (no conectado)
  
### Sensores de Ultrasonido (Modelo US-016)

Contamos con dos dispositivos de ultrasonido, que operan como sensores de distancia. Estos sensores, del modelo US-016, operan a 5V y 3.8 mA y cuentan con un rango de 0 a 70 grados centígrados. Cada sensor dispone de cuatro pines de conexión, con funciones específicas:

- GND y VCC: Pines de alimentación.
- Pin RANGE: Controla el rango de acción del sensor (3m o 1m de distancia de detección). En nuestro caso, conectamos este pin a Vin de la placa Arduino, estableciendo así el rango en 1 metro.
- Salida Analógica (AO): Proporciona una salida continua en un rango de aproximadamente 10 a 1024.

Para la conexión con la placa Arduino, la salida analógica se conecta directamente a través de los siguientes pines:

- Sensor Izquierdo: Pin A9 (Entrada Analógica) en la placa Arduino.
- Sensor Derecho: Pin A8 (Entrada Analógica) en la placa Arduino.

Con esta configuración, los sensores de ultrasonido proporcionarán una respuesta continua sobre la distancia en su rango de acción específico.

### Driver de Potencia (Modelo L298N)

El driver de potencia seleccionado es el modelo L298N, el cual incorpora un regulador de potencia. Las conexiones necesarias para su funcionamiento son las siguientes:

- **Entrada de 5V+:** Conectada al multiconector 1 para proporcionar la alimentación necesaria al regulador de potencia.
- **Entrada de 12V+:** Conectada al primer polo del interruptor (Switch).
- **Entradas IN1, IN2, IN3, e IN4:** Conectadas a los pines 10, 11, 12 y 13 respectivamente en la placa Arduino, para controlar la dirección del movimiento y la velocidad de los motores.

Además de la conexión a tierra GND , el driver de potencia dispone de 4 salidas, dos para cada motor, izquierdo y derecho. 


### Motores:

Explicaremos ahora la configuración de los motores empleados para la movilidad del robot PIERO. Se trata de motores de 12V DC y 170 RPM, modelo JGA-25-370, equipados con encoders ópticos o Hall.

- **Modelo:** JGA-25-370
- **Voltaje:** 12V DC
- **Velocidad:** 170 RPM
- **Encoders:** Ópticos o Hall
- **Salidas de Encoders:** Cuadratura (Dos salidas en forma de tren de pulsos desfasadas en un 90%)

Estos motores con encoders permiten determinar tanto la velocidad de giro como su sentido (hacia adelante o retroceso), gracias a las dos salidas en forma de tren de pulsos desfasadas en un 90%.


# Motores

Esta tarea consiste en desarrollar un modelo destinado a controlar motores. Para la programación de la placa Arduino, es esencial agregar una librería específica para Arduino en Simulink. Una vez hecho esto, incorporamos un bloque de PWM que proporcionará al motor una Señal de Modulación de Pulso. 
 
 ![PWM](https://github.com/Escuela-de-Ingenierias-Industriales/LaboratorioRobotica-lr2023grupo04/blob/c8a4a450a55ae6e0b820ab7be42e22f7c512f36f/Im%C3%A1genes/Model%20Motor/PWM.png)

Dado que no conocemos la correspondencia entre la dirección y a qué motor se refiere cada pin, realizaremos los test necesarios para cononcer a que pin va asociado cada dirección.

- PIN 13: Izquierda Enable
- PIN 12: Izquierda Hacia Delante
- PIN 11: Izquierda Hacia Atrás
- PIN 10: Derecha Hacia Atrás
- PIN 9: Derecha Hacia Delante
- PIN 8: Derecha Enable

# Señalización y Batería

Este proyecto en Matlab tiene como objetivo desarrollar un modelo para decodificar una entrada decimal en el rango de 0 a 15. La representación binaria de este número consta de 4 bits, los cuales activarán colores individuales (R, G y B) y un último bit para controlar el parpadeo.

## Descripción del Modelo

El propósito principal de este circuito es conectarlo a un sensor de batería para indicar si la misma se encuentra en un nivel adecuado de voltaje para su correcto funcionamiento o si está por debajo de un umbral. Cuando la batería alcanza un voltaje crítico, su uso podría deteriorarla rápidamente.

### Funcionamiento

1. **Entrada Decimal:** Utilizamos una entrada decimal que se ajusta manualmente desde Matlab, la cual posteriormente conectaremos al sensor de la batería.

2. **Bloques Bitwise como Puertas AND:** La entrada decimal pasa por 4 bloques Bitwise configurados como puertas AND. Cada bloque realiza una operación AND con un número específico en binario (8, 4, 2, 1), extrayendo información de un solo bit.

3. **Salida de los Bloques Bitwise:** El resultado de cada operación AND será 8 si el bit correspondiente en la entrada es 1 y 0 si es 0. La salida se dirige a una puerta lógica, donde solo nos interesa si el valor es 0 (0 lógico) o diferente de cero (1 lógico).


# Evita Paredes

Después de desarrollar los modelos para los LEDs, motores y sensores de ultrasonido, se propone la implementación de un controlador que evite las paredes. El objetivo es crear un controlador lineal cruzado que relacione la distancia de los sensores con la velocidad de los motores y, al mismo tiempo, muestre un color RGB específico según la acción que esté realizando. La idea principal es la siguiente:

- Cuando uno de los sensores detecta una distancia menor a un valor específico, los motores reducen su velocidad de forma cruzada. Es decir, el sensor izquierdo reduce la velocidad del motor derecho, y el sensor derecho reduce la velocidad del motor izquierdo.

- Cuando ambos sensores detectan cercanía a la pared, por ejemplo, en una esquina, los motores se detienen.

- Se asigna un color RGB específico para cada una de las distintas acciones programadas.

Para llevar a cabo esta tarea, se agregan los modelos creados en un modelo TOP al que llamaremos "Piero". Una vez añadidos, creamos dos subsistemas que nos permitan controlar los sensores y actuadores. Para relacionar la distancia medida por los sensores ultrasonidos con el LED RGB, se crea el subsistema "Señalización".

# Encoders 

## S-Function

El bloque "PruebaEncodersSfunction" desempeña un papel crucial en la calibración del PIERO. Se encarga de leer los datos de los ejes de las ruedas, como velocidad y sentido, gracias a su construcción electrónica en cuadratura. Una mala calibración o funcionamiento de este bloque puede resultar en dispersiones enormes respecto a las consignas dadas.

Es importante garantizar la correcta conexión física de los componentes (Motores y Encoders), ya que un fallo de conexión podría detener la medición de datos o la ejecución de las instrucciones asignadas.

Para lograr esto, se incluye una S-Function que añade un código C para recibir los datos de los encoders desde los pines asignados. Estos datos se reciben en formato de contador de pulsos, un número entero positivo o negativo, creciente o decreciente según el sentido de giro de la rueda (Pulsos).

# Función de Transferencia

Para obtener la función de transferencia que modela el comportameinto de nuestro robot detallaremos una consecución de pasos que se describen a continuación:

1. Mediante los subsistemas de motor y encoders obtendremos una matriz con los valores de respuesta de cada rueda. 

2. Con dichos datos, obtenidos de la matriz, a partir de la app System Indentification Toolbox:

2.1 Comprobación de que la rueda izquierda sigue la señal de entrada

2.2 De la misma manera para la rueda derecha

# Seguimiento de trayectorias con persecución pura y programación con mfunction

# Control de trayectorias con señales de relés y diagramas de estados
