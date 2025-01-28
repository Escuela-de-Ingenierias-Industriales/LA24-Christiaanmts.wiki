Control Servo
![imagen](https://github.com/user-attachments/assets/fcb686fd-e8b2-41b5-8590-e8cb76883021)

== Control de Servo para Barrido Frontal en Arduino ==

=== Propósito ===
Controlar el movimiento de un servo motor conectado a un Arduino para realizar un '''barrido continuo de 180 grados''' (de -90° a 90°) sobre la parte frontal del robot.

=== Descripción ===
Este sistema genera una señal que oscila continuamente entre -90° y 90°, permitiendo que el servo cubra un área frontal mediante un movimiento repetitivo.

* Se utiliza un '''Integrator''' para generar el movimiento suave.
* Un '''Switch''' alterna entre una pendiente positiva y negativa para invertir la dirección del barrido.
* La señal es adaptada para ser enviada al '''Arduino Servo Write''', que controla el servo.

=== Componentes clave ===

==== 1. Generación de pendiente ====
* Un bloque '''Ramp''' genera una señal inicial.
* Un '''Switch''' selecciona la pendiente ('''90''' o '''-90''') dependiendo de la dirección del movimiento.

==== 2. Lógica de inversión de dirección ====
* Dos bloques '''Compare To Constant''' detectan si la señal ha alcanzado los límites (''>= 90'' o ''<= -90'').
* Un bloque '''OR''' combina estas señales para alternar la dirección.
* Un '''Memory''' estabiliza la señal de control del '''Switch'''.

==== 3. Control de movimiento ====
* Un '''Integrator''' acumula la pendiente para generar la señal de barrido.
* Un '''bloque +90''' ajusta la señal al rango ''0-180°'' (compatible con el servo).
* Un '''bloque uint8''' convierte la señal al formato requerido.

==== 4. Envío de comando al servo ====
* El '''Arduino Servo Write''' recibe la señal final y controla el movimiento del servo en el '''pin 4'''.

=== Funcionamiento ===
# Se genera una pendiente inicial con el '''Ramp'''.
# El '''Switch''' selecciona una pendiente positiva ('''90''') o negativa ('''-90''').
# El '''Integrator''' acumula esta pendiente, generando un '''barrido continuo'''.
# Cuando la señal alcanza ''>= 90'' o ''<= -90'', los bloques '''Compare To Constant''' activan el '''OR''', que invierte la dirección en el '''Switch'''.
# La salida del '''Integrator''' es desplazada por ''+90'' para adaptarla al rango ''0-180°'' y luego convertida a '''uint8'''.
# El '''Arduino Servo Write''' recibe la señal procesada y mueve el servo en un barrido continuo.

=== Resultado esperado ===
✔️ El servo oscilará continuamente entre '''0° y 180°''', cubriendo toda la parte frontal del robot sin detenerse.  
✔️ La dirección cambiará automáticamente al alcanzar los límites, generando un '''barrido estable y repetitivo'''.  

=== Notas adicionales ===
* Este sistema se basa en un '''control en lazo abierto''', por lo que el servo '''no recibe feedback''' sobre su posición.
* Si el servo no realiza el barrido correctamente, verificar los valores de los bloques '''Compare To Constant''' y la salida del '''Switch'''.
* Es posible ajustar la velocidad del barrido modificando la pendiente ('''90''' o '''-90''') en el '''Switch'''.
