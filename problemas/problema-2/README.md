# Problema 2: Módulo Lógico-Financiero (Evaluador de Impuestos)
## Enunciado y propósito
Determinar de forma automática la categoría fiscal, el porcentaje de impuesto aplicable (0%, 8% o 16%), el monto
del impuesto y el importe total a pagar en la compra de equipo tecnológico, evaluando dos proposiciones lógicas
relacionadas con subsidios educativos.
## Entradas y salidas
- **Entradas:**
 - `con1` (p): Entero (`1` si el comprador es estudiante acreditado, `0` en caso contrario). Validado en rango `0`
a `1`.
 - `con2` (q): Entero (`1` si el equipo pertenece al catálogo educativo, `0` en caso contrario). Validado en rango
`0` a `1`.
 - `costo`: Número real positivo (`double`) correspondiente al precio base del equipo.
 - `var_cont2`: Entero (`1` para realizar otra operación, `0` para salir).
- **Salidas:**
 - Costo base, categoría (`IMP. REDUCIDO` o `IMP. GENERAL`), porcentaje aplicado (`0%`, `8%` o `16%`), monto del
impuesto e importe total a 2 decimales.
## Procedimiento de solución
Tabla de verdad evaluada sobre `con1` (p) y `con2` (q):
| p (Estudiante) | q (Catálogo educativo) | Regla lógica | Tasa de impuesto |
| :---: | :---: | :--- | :---: |
| 1 (V) | 1 (V) | p AND q | **0%** (Exención) |
| 1 (V) | 0 (F) | (p AND NOT q) OR (NOT p AND q) | **8%** (Reducido) |
| 0 (F) | 1 (V) | (p AND NOT q) OR (NOT p AND q) | **8%** (Reducido) |
| 0 (F) | 0 (F) | NOT p AND NOT q | **16%** (General) |
Con la tasa seleccionada:
- `impuesto = costo * tasa`
- `importe_total = costo + impuesto`
## Explicación de las partes principales del programa
- **Validación binaria (`do-while`):** Rechaza valores distintos de `0` o `1` en `con1` y `con2` y vuelve a
solicitar el dato.
- **Evaluación proposicional (`if` con `&&` y `||`):** Determina exactamente la categoría y tasa fiscal.
- **Formato financiero (`printf`):** Imprime los montos redondeados a 2 decimales.
## Instrucciones de compilación y ejecución
Desde la raíz del repositorio en Git Bash:
 javac problemas/problema-2/src/Problema2.java
 java -cp problemas/problema-2/src Problema2
### Ejemplo explicado
Entradas: `con1 = 0`, `con2 = 0`, `costo = 4000`.
- Aplica tasa general de **16%**: `impuesto = 4000 * 0.16 = 640.00`, `importe_total = 4640.00`.
Salida en consola:
 * COSTO: 4000.00
 * CATEGORIA: IMP. GENERAL
 * IMPUESTO: 16%
 * TOTAL IMPUESTO: 640.00
 * IMPORTE TOTAL: 4640.00
## Pruebas manuales
Consulta los diez casos verificados en [pruebas/casos-prueba.md](pruebas/casos-prueba.md).
