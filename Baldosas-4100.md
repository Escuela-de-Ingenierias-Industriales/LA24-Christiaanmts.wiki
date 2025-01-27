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
3. Cuando la distancia supera los 4,1 metros, los motores se detienen. Como las baldosas de mi casa miden 41 cm cada uno, tendría que recorrer 10 baldosas para llegar a los 4,1 metros que tenemos como límite en nuestro switch. Adjunto foto de la baldosa, y vídeo del recorrido que debe hacer mi robot:

![WhatsApp Image 2025-01-27 at 12 39 46](https://github.com/user-attachments/assets/51f324bc-a2b3-45de-a789-36200fc919d2)

[![Video](https://img.youtube.com/vi/l6nk3wvIrVg/0.jpg)](https://youtube.com/shorts/l6nk3wvIrVg)

Una vez visto el recorrido, cargo el sistema en mi placa Arduino y echo a andar a mi robot. Adjunto vídeo:

[![Video](https://img.youtube.com/vi/AbO4il6EM5E/0.jpg)](https://youtube.com/shorts/AbO4il6EM5E)

He de destacar que he configurado el switch para que cuando los encoders de distancia superen la distancia indicada (4,1 metros), el robot se pare (se ve en la entrada superior al bloque switch). Sin embargo, para un motor, pero el otro no. No entiendo la razón por la que ocurre este hecho.