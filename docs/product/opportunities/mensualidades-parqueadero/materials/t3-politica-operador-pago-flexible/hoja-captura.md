# T3 · Hoja de captura

Una fila por persona. Toda la información es `real` (participantes reales del segmento: el operador y
los dueños de su cartera).

| # | Rol (The Parking / dueño) | Nombre | Parqueadero(s) | ¿Lista de espera? (sí/no) | Respuesta (`acepta` / `acepta con condiciones` / `rechaza`) | Condiciones, textuales | ¿La condición cambia el mecanismo? (sí/no) | Por qué rechaza | Parqueadero comprometido | Fecha de inicio | Fecha de la reunión | Procedencia |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | The Parking | | | | | | | | | | | real |
| 2 | dueño | | | | | | | | | | | real |
| 3 | dueño | | | | | | | | | | | real |
| 4 | dueño | | | | | | | | | | | real |

**Compromiso** = `acepta`, con parqueadero y fecha de inicio dentro del próximo ciclo. Sin fecha, no
cuenta.

**Cambia el mecanismo** = la condición quita o altera alguno de los tres puntos (por ejemplo, pago fuera
de taquilla sin días de gracia, o menos de 5 días).

## Consolidado

- The Parking se compromete: sí / no
- Dueños que se comprometen: __ de 3
- ¿Al menos uno de los 3 dueños entrevistados tiene lista de espera? sí / no

| Resultado | Regla |
|---|---|
| `continue` | The Parking se compromete **y** al menos 1 de 3 dueños se compromete |
| `change` | aceptan solo con condiciones que cambian el mecanismo. Esa versión necesita su propia prueba |
| `discard` | The Parking rechaza, **o** rechazan los 3 dueños |

Resultado: ______
