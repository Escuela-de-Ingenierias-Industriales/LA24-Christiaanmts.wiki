![imagen](https://github.com/user-attachments/assets/68ccf9d7-3880-4d47-8a13-f2a9f7432b0f)

Este método utiliza como base el modelo cinemático de Piero estudiado en otras páginas de la wiki, pero añadiendo una entrada que nos permite el seguimiento de trayectorias. Este método utiliza un bloque propio de Simulink llamado Pure Pursuit. Este bloque es realmente útil ya que sólo debemos configurar tres parámetros para usarlo: velocidad lineal = 0.205 (m/s), velocidad angular = 0.75 (rad/s) y lookahead distance = 0.3 (m). Esta distancia lookahead es la distancia hacia adelante desde la posición actual del vehículo hasta un punto en la trayectoria deseada que el vehículo debe usar como referencia para ajustar su dirección o control. En términos simples y/o vulgares: es la distancia "hacia adelante" que el algoritmo utiliza para "mirar" o prever la trayectoria a seguir. Con estos parámetros configurados, sólo tenemos que añadir los waypoints necesarios mediante una constante. Estos waypoints son los puntos clave en la trayectoria del robot. También hay que añadir la pose del robot en cada momento para que este bloque funcione, pero gracias al modelo cinemático contamos con esta información en todo momento.

Una vez analizado todo el modelo al completo, realizamos una simulación para comprobar su funcionamiento: 

![imagen](https://github.com/user-attachments/assets/76d4b8eb-958f-491e-b93e-248c618472cd)

Estos resultados son correctos y el robot sigue la trayectoria deseada. Podemos destacar que los giros los realiza de forma correcta, aunque necesita abrirse más de lo necesario para poder establecerse correctamente. Podemos concluir que este método es bastante correcto para el control de trayectorias, ya que nos permite realizar el seguimiento sin realizar apenas implementación, más que añadir una constante con los waypoints clave.

Por último, es conveniente implementar el modelo en el Piero real para comprobar de manera visual si realiza la trayectoria de forma correcta. El resultado obtenido aparece en el siguiente vídeo: 


### Propósito:
El objetivo de este modelo es implementar el algoritmo Pure Pursuit para permitir que el robot siga una serie de puntos predefinidos en un espacio bidimensional.

### Descripción:
- El bloque de puntos de referencia ("Waypoints") define las posiciones deseadas para el robot.
- El algoritmo Pure Pursuit calcula las velocidades lineales y angulares necesarias para que el robot alcance los puntos de referencia de manera suave.
- La cinemática inversa (`MCI`) traduce las velocidades calculadas en comandos para las ruedas individuales.
- La cinemática directa (`MCD`) permite monitorear el movimiento del robot y calcular su posición mediante el subsistema de odometría.

### Funcionamiento:
![PurePursuitS SImulación](https://github.com/user-attachments/assets/44158d5f-4e8f-4dd8-861d-abc426439197)

1. El algoritmo Pure Pursuit toma como entrada la posición actual del robot y los puntos deseados.
2. Calcula las velocidades necesarias para minimizar el error entre la posición actual y el objetivo inmediato.
3. La posición y trayectoria del robot se grafican en el bloque `XY Graph` para visualización.
![XY Graph PurePursuitS](https://github.com/user-attachments/assets/72d11db3-de17-4933-964d-202dedf9f2ca)

### Componentes clave:
- Bloques: `Waypoints`, `MCI`, `PieroControladoV`, `MCD`, `Odometría`.
- Salida visual: Gráfico XY.

También hay un modelo con el mismo objetivo al descrito pero usando una función de Matlab. Adjunto foto:

![imagen](https://github.com/user-attachments/assets/fddd392e-ebbe-48da-a82d-d49f6f8c6fa0)
 
Este modelo es muy parecido al anterior, con la principal diferencia que en este caso el seguimiento de la trayectoria lo programaremos manuelamente en lugar de realizar el bloque Pure Pursuit. El código que implementa el bloque MATLAB function es el siguiente:  

![imagen](https://github.com/user-attachments/assets/c1630b83-1a00-4fc5-9f30-460ef373781a)

El código hace que el robot siga una lista de puntos (waypoints). Usa la posición actual (x,y,O) y busca el próximo waypoint que esté fuera de un rango de lookahead distance (LA).

    1. Si está cerca del waypoint actual (<LA), pasa al siguiente.
    2. Calcula la orientación O hacia el nuevo waypoint.
    3. Ajusta la velocidad v: rápido si lejos o lento si cerca.
    4. Detiene el robot si alcanza el último waypoint.

Las salidas de este bloque son la velocidad v, la orientación o, y el índice de waypoint actual i1. Este método optimiza el seguimiento evitando zigzags. Hay que destacar el uso de un controlador PD para realizar el control de orientación. Una vez analizado el código implementado, analizaremos si realiza correctamente el seguimiento de la trayectoria:

![imagen](https://github.com/user-attachments/assets/8538ab23-a7d9-451f-9f2f-d564ce4bccef)

Podemos ver que los resultados no son del todo los esperados. La cuestión es que este método parece no funcionar correctamente cuando existen waypoints con distancias menores a las anteriores. Tras un extenso análisis, no hemos llegado a conseguir una buena buena modificación del código para mejorar esto, por lo tanto comprobaremos que la trayectoria Salir de clase se realice correctamente para confirmar lo dicho. La constante en este caso es: 

![imagen](https://github.com/user-attachments/assets/8e2d7b07-819a-485f-b40f-87dd2fa70078)

Los resultados obtenidos son los que aparecen a continuación:

![imagen](https://github.com/user-attachments/assets/90b057b2-2a1f-44f8-9913-419d2fce32f1)

Se observa que el seguimiento de la trayectoria se realice correctamente, aunque existen un gran número de errores en la orientación de Piero.

Podemos finalizar diciendo que este método no es recomendable ya que no es capaz de realizar un buen seguimiento de la trayectoria cuando existen waypoints que se encuentran a distancias menores de los anteriores, y aunque no existieran, el error en orientación es demasiado grande como para considerarlo un buen método.
---