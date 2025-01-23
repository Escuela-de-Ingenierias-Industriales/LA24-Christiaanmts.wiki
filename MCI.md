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
- d es la distancia entre las ruedas.
