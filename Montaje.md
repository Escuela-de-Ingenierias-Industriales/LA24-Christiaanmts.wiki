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