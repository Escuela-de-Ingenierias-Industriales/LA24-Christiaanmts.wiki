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
