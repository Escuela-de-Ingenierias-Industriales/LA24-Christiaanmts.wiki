![imagen](https://github.com/user-attachments/assets/0e250282-cc1d-405a-83c2-82366aeabc98)

Como podemos ver, este modelo se basa en el seguimiento de una trayectoria usando persecución pura que ya hemos visto en otra página de esta wiki. El modelo se cimienta en el uso del bloque Pure Pursuit para el seguimiento de la trayectoria junto con el modelo cinemático de Piero. Además, se incluye un diagrama de estados y su correspondiente lógica para evitar obstáculos de forma correcta.

Antes de analizar el diagrama de estados, hay que destacar que este modelo utiliza el subsistema sensores para recibir información de la distancia más cercana a un obstáculo. También se utiliza un timer para que comience la detección de distancias a los 2 segundos de comenzar la trayectoria, para evitar errores en la inicialización del modelo. Analicemos, ahora sí, el diagrama de estados: 

![imagen](https://github.com/user-attachments/assets/b8c37a6b-c814-4815-8504-ed0c7578bd85)

Este diagrama de estados es bastante sencillo. La idea es que según donde se encuentre el obstáculo, se realizará el giro hacia la izquierda o a la derecha, según corresponda. Es importante tener en cuenta que si nos encontramos un obstáculo de frente, el giro que se realizará será de 90 grados para poder salir de ahí y volver a la trayectoria cuanto antes.

Para comprobar el correcto funcionamiento de este modelo, como tiene en cuenta la distancia captada por los sensores, será necesario implementarlo en hardware y visualizarlo en directo. El resultado puede verse en el siguiente vídeo: 



 
### Propósito:
Permite al robot seguir una trayectoria predeterminada mientras evita obstáculos detectados en su camino.

### Descripción:
Este modelo combina las capacidades de navegación y detección de obstáculos. Los sensores del robot detectan objetos cercanos, y el sistema ajusta dinámicamente la trayectoria para esquivarlos mientras registra la odometría. Este modelo es clave para ambientes no estructurados.

### Componentes clave:
- Subsistemas: `sensores`, `MCI`, `MCD`, `Odómetria`.
- Bloques de decisión para ajustar velocidades.

### Funcionamiento:
![TrayectoriaObstaculos Simulación](https://github.com/user-attachments/assets/2640f703-adf6-4c5c-b8ba-2df40fc748da)

1. El robot sigue una trayectoria definida por puntos.
2. Los sensores detectan obstáculos a una distancia específica.
3. Se ajustan las velocidades de las ruedas para rodear el obstáculo.
4. La nueva trayectoria se registra y se grafica en tiempo real.

La máquina de estados usada es la siguiente:

![imagen](https://github.com/user-attachments/assets/18b670be-7f86-41f8-a9bd-19f433b98379)

---