# T5 · Hoja de captura y consolidado

Se llena con las dos fichas recibidas. Procedencia de ambas: `real` (responsables técnicos de Flypass y
de The Parking). **Owner: tech.**

## 1. Lo que estimó cada equipo

| Pieza | Flypass: semanas | Flypass: COP | The Parking: semanas | The Parking: COP | Dependencias declaradas |
|---|---|---|---|---|---|
| (a) Pago manual | | | | | |
| (b) Cobro automático opcional | | | | | |
| (c) Cargo a tarjeta de crédito | | | | | |
| (d) Conciliación diaria | | | | | |
| (e) Factura electrónica a nombre del usuario | | | | | |
| **Plazo de su parte, todo (a)+(b)+(c)+(d)+(e)** | | — | | — | |
| **Plazo de su parte, sin tarjeta (a)+(b)+(d)+(e)** | | — | | — | |
| **Plazo de su parte, solo (a)+(d)+(e)** | | — | | — | |

Quién estimó y fecha: Flypass ______ · The Parking ______

## 2. Cómo se calcula el total

- **Costo total** = suma de los costos de las piezas de los dos equipos.
- **Plazo total** = el mayor de los dos plazos de cada equipo, más las semanas en que un equipo queda
  esperando al otro según las dependencias cruzadas. Si una dependencia no dice desde qué semana, se
  suman los plazos de los dos equipos.
- Lo mismo para cada combinación, con los costos de sus piezas y el plazo que cada equipo dio para ella.

| | Plazo total (semanas) | Costo total (COP) | ¿Cabe? (≤ 4 semanas **y** ≤ $30 M) |
|---|---|---|---|
| Todo, (a)+(b)+(c)+(d)+(e) | | | sí / no |
| Versión de la spec, (a)+(b)+(d)+(e) | | | sí / no |
| Solo (a)+(d)+(e) | | | sí / no |

## 3. Resultado

| Resultado | Regla |
|---|---|
| `continue` | cabe la versión de la spec, (a)+(b)+(d)+(e). Si además cabe la tarjeta (c), queda como dato descriptivo: está fuera de alcance de la spec |
| `change` | solo caben (a)+(d)+(e): A1 sale primero en manual y el cobro automático pasa a una fase siguiente. Es otra versión, y el dato de la casilla en T1 y T6 queda como descriptivo |
| `discard` | ni (a)+(d)+(e) caben. La factura (e) no se negocia: sin ella no hay versión mínima |

Resultado: ______
