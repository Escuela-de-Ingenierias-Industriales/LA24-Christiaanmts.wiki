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