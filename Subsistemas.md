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

Los controladores PID quedan configurados de la siguiente manera: 
![imagen](https://github.com/user-attachments/assets/330d6306-1ff0-4ca6-b8af-fa99fbbe4500)
![imagen](https://github.com/user-attachments/assets/978fe990-c06b-4a08-9ee7-7bac78d8370c)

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
- d es la distancia entre las ruedas (En mi caso, d es igual a 17,5 cm (distancia rueda-rueda)).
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
- d es la distancia entre las ruedas (En mi caso, d es igual a 17,5 cm (distancia rueda-rueda)).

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

Este subsistema contiene la función de transferencia correspondiente a la rueda izquierda y derecha respectivamente para poder realizar simulaciones sin tener que realizar implementación hardware. Con todo esto, podemos crear el subsistema Piero, que tiene la siguiente forma:

![imagen](https://github.com/user-attachments/assets/92f2be61-0784-49fa-b552-314ffb3c223d)

La idea de este subsistema es que Simulink es capaz de elegir entre PieroModel o PieroHw según queramos realizar la simulación conectando al hardware o prescindiendo de él, y obtendremos el mismo resultado. 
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

Este es un subsistema que utiliza la información obtenida en el ensayo con la rampa para poder crear una LUT para cada rueda. El objetivo es que, sea cual sea la entrada en metros/segundo, se pueda conseguir un dato fiable de PWM que posteriormente conllevará que nuestro Piero se mueva a la velocidad deseada. La LUT creada para la rueda izquierda es la siguiente:

![imagen](https://github.com/user-attachments/assets/64e24b29-0544-4ff4-a681-53340ed70d1b)

Se procederá de manera idéntica para la rueda derecha. 
Al final de la explicación adjuntaremos un vídeo para validar su funcionamiento.

### Descripción:
Transforma la velocidad deseada en valores PWM utilizando tablas de búsqueda (lookup tables).

### Componentes:
- **Entradas:**
  - Velocidad deseada (m/s).
- **Salidas:**
  - Señales PWM para cada motor.
- **Bloques principales:**
  - Tablas de búsqueda (1-D Lookup Table).
![imagen](https://github.com/user-attachments/assets/903d0d33-c1ec-460b-8869-1a25eedf5464)

### Funcionamiento:
Las tablas convierten directamente la velocidad deseada en el valor PWM necesario para alcanzarla.

---

## **7. Subsistema: Encoders y Cálculo de Distancia (encoders_distancia)**

![imagen](https://github.com/user-attachments/assets/dd1426a4-da31-4766-a0bc-1a1ec613448c)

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
Para obtener la resolución de nuestro encoder debemos dar una vuelta a nuestra rueda y ver lo que aparece en nuestro display. En mi caso, he dado 2 vueltas para una mayor precisión, obteniendo la siguiente salida por display:
![imagen](https://github.com/user-attachments/assets/d18d0457-11fc-4813-b36d-6bc870a17a35)

Luego, la resolución del encoder es igual a 3943/2 = 1971.5. Por tanto, nuestra ganancia queda: 

![imagen](https://github.com/user-attachments/assets/cbf80792-5da3-47bd-b62a-aefa9a843c8a)

2. Esta distancia se utiliza posteriormente para calcular la velocidad y la odometría.

---

## **8. Subsistema: Encoders y Velocidad (encoders_velocidad)**

![imagen](https://github.com/user-attachments/assets/9accdf8e-a3b3-4690-b8bf-953a365d5cf1)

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

## **12. Piero Controlado velocidad**

![imagen](https://github.com/user-attachments/assets/26ec8062-60e0-4815-a598-69f8d42a8c84)


Este subsistema es bastante parecido al modelo de Bucle cerrado analizado en otra de las páginas de esta wiki. La función de este subsistema es convertir las velocidades lineales recibida de cada rueda en movimiento de las ruedas para su movimiento, por lo que la salida será en metros/segundo. Se añade un bloque memory para retener el valor de la señal de entrada del tiempo anterior para realizar la realimentación del sistema.
---

Con esto, completo la descripción de los subsistemas del proyecto PIERO en Simulink, asegurándome de detallar cómo cada componente contribuye al control y la funcionalidad del robot en su totalidad.