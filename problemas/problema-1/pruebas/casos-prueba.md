# Casos de Prueba — Problema 1: Módulo Geométrico-Vectorial

Todos los casos fueron ejecutados en `Problema1.java` y verificados contra cálculo analítico mediante la fórmula de distancia euclidiana $d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$.

| Caso | Entrada P1 | Entrada P2 | $\Delta x$ Esperado | $\Delta y$ Esperado | Magnitud Esperada | Resultado Obtenido | Estado |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | `2,3` | `5,7` | `3.00` | `4.00` | `5.00` | $\Delta x = 3.00$, $\Delta y = 4.00$, Magnitud = `5.00 UNIDADES` | Aprobado |
| **2** | `-5,-3` | `5,12` | `10.00` | `15.00` | `18.03` | $\Delta x = 10.00$, $\Delta y = 15.00$, Magnitud = `18.03 UNIDADES` | Aprobado |
| **3** | `10,-4` | `-6,-4` | `-16.00` | `0.00` | `16.00` | $\Delta x = -16.00$, $\Delta y = 0.00$, Magnitud = `16.00 UNIDADES` | Aprobado |
| **4** | `0,0` | `-7,-24` | `-7.00` | `-24.00` | `25.00` | $\Delta x = -7.00$, $\Delta y = -24.00$, Magnitud = `25.00 UNIDADES` | Aprobado |
| **5** | `4.5,-2.5` | `-1.5,5.5` | `-6.00` | `8.00` | `10.00` | $\Delta x = -6.00$, $\Delta y = 8.00$, Magnitud = `10.00 UNIDADES` | Aprobado |
| **6** | `9.99,6.867` | `25.26,132` | `15.27` | `125.13` | `126.06` | $\Delta x = 15.27$, $\Delta y = 125.13$, Magnitud = `126.06 UNIDADES` | Aprobado |
| **7** | `3,2` | `3,10` | `0.00` | `8.00` | `8.00` | Aviso `ERROR! NO SE PUEDE CALCULAR PENDIENTE, DIVISION ENTRE CERO`, $\Delta x = 0.00$, $\Delta y = 8.00$, Magnitud = `8.00 UNIDADES` | Aprobado |
| **8** | `4,4` | `4,4` | `0.00` | `0.00` | `0.00` | Aviso `ERROR! NO SE PUEDE CALCULAR PENDIENTE, DIVISION ENTRE CERO`, $\Delta x = 0.00$, $\Delta y = 0.00$, Magnitud = `0.00 UNIDADES` | Aprobado |
| **9** | `-120.5,85.2` | `340.75,-210.4` | `461.25` | `-295.60` | `547.84` | $\Delta x = 461.25$, $\Delta y = -295.60$, Magnitud = `547.84 UNIDADES` | Aprobado |
| **10** | `0.001,0.002` | `0.004,0.006` | `0.00` | `0.00` | `0.01` | $\Delta x = 0.00$, $\Delta y = 0.00$, Magnitud = `0.01 UNIDADES` | Aprobado |

## Cobertura de escenarios
- **Casos 1–4:** Cuadrantes positivos, negativos, cruces por el origen y vectores horizontales.
- **Casos 5–6:** Coordenadas reales con decimales y escalas asimétricas.
- **Casos 7–8:** Casos límite con $\Delta x = 0$ (recta vertical y puntos coincidentes) donde se activa la protección contra división entre cero.
- **Casos 9–10:** Magnitudes grandes y diferencias microscópicas cercanas a cero.
