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