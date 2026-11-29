# Problema 1: Módulo Geométrico-Vectorial

## Enunciado y propósito
Automatizar el cálculo de los incrementos en los ejes X y Y y la magnitud del vector formado entre dos puntos P1(x1, y1) y P2(x2, y2) del plano cartesiano, evitando errores manuales con números negativos, decimales o magnitudes grandes.

## Entradas y salidas
- **Entradas:**
  - `P1`: Cadena con formato `x1,y1` (números reales positivos, negativos o decimales separados por coma).
  - `P2`: Cadena con formato `x2,y2` (números reales separados por coma).
  - `var_cont1`: Entero (`1` para realizar otra operación, `0` para finalizar).
- **Salidas:**
  - Coordenadas registradas de P1 y P2, incremento en X, incremento en Y y magnitud del vector en unidades (a 2 decimales).
  - Aviso de error si el incremento en X es 0 al validar la pendiente.

## Procedimiento de solución
1. Leer P1 y P2 como texto y dividir cada cadena por la coma (`,`) para convertir las coordenadas a `double`.
2. Calcular incrementos: `deltax = x2 - x1` y `deltay = y2 - y1`.
3. Validar división entre cero: si `deltax == 0`, mostrar aviso y asignar `m = 0.0`; de lo contrario calcular `m = deltay / deltax`.
4. Calcular la magnitud del vector: `distancia = Math.sqrt(Math.pow(deltax, 2) + Math.pow(deltay, 2))`.
5. Mostrar el resumen y preguntar si se desea realizar otro cálculo.

## Explicación de las partes principales del programa
- **Separación de cadenas (`split(",")` + `.trim()`):** Permite ingresar el par ordenado en una sola línea ignorando espacios accidentales.
- **Validación condicional (`if (deltax == 0)`):** Protege el cálculo de la pendiente contra división entre cero.
- **Ciclo `do-while`:** Permite ejecutar múltiples corridas sin reiniciar el programa.

## Instrucciones de compilación y ejecución
Desde la raíz del repositorio en Git Bash:
    javac problemas/problema-1/src/Problema1.java
    java -cp problemas/problema-1/src Problema1

### Ejemplo explicado
Entradas: P1 = `9.99,6.867` y P2 = `25.26,132`.
- Incremento en X: `25.26 - 9.99 = 15.27`
- Incremento en Y: `132 - 6.867 = 125.133` (redondeado: `125.13`)
- Magnitud: `sqrt(15.27^2 + 125.133^2) = 126.06` unidades

Salida en consola:
    * COORDENADAS P1:            (9.99 , 6.867)
    * COORDENADAS P2:            (25.26 , 132.0)
    * INCREMENTO EN X:           15.27
    * INCREMENTO EN Y:           125.13
    * MAGNITUD DEL VECTOR:       126.06 UNIDADES

## Pruebas manuales
Consulta los diez casos verificados en [pruebas/casos-prueba.md](pruebas/casos-prueba.md).
