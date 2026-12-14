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
| **Plazo de su parte, (a)+(b)+(c)+(d)** | | — | | — | |
| **Plazo de su parte, solo (a)+(d)** | | — | | — | |

Quién estimó y fecha: Flypass ______ · The Parking ______

## 2. Cómo se calcula el total

- **Costo total** = suma de los costos de las piezas de los dos equipos.
- **Plazo total** = el mayor de los dos plazos de cada equipo, más las semanas en que un equipo queda
  esperando al otro según las dependencias cruzadas. Si una dependencia no dice desde qué semana, se
  suman los plazos de los dos equipos.
- Lo mismo para **solo (a)+(d)**, con los costos de (a) y (d) y el plazo de "solo (a)+(d)".

| | Plazo total (semanas) | Costo total (COP) | ¿Cabe? (≤ 4 semanas **y** ≤ $30 M) |
|---|---|---|---|
| (a)+(b)+(c)+(d) | | | sí / no |
| Solo (a)+(d) | | | sí / no |

## 3. Resultado

| Resultado | Regla |
|---|---|
| `continue` | las cuatro piezas caben |
| `change` | solo caben (a)+(d): A1 sale primero en manual y el cobro automático pasa a una fase siguiente. Es otra versión, y el dato de la casilla en T1 queda como descriptivo |
| `discard` | ni (a)+(d) caben |

Resultado: ______
