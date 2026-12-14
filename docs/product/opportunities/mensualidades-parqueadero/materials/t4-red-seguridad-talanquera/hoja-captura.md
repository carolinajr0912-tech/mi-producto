# T4 · Hoja de captura

Una fila por persona. Toda la información es `real` (participantes reales del segmento: los dueños de la
cartera de The Parking y el operador). **Solo cuentan para el umbral los dueños.** La respuesta de The
Parking se anota como contexto.

| # | Rol | Nombre | Parqueadero | ¿Lista de espera? (sí/no) | Respuesta (`acepta` / `acepta con condiciones` / `rechaza`) | Condiciones, textuales | ¿La condición cambia el mecanismo? (sí/no) | Por qué rechaza | Parqueadero donde acepta probarla | Fecha de la reunión | Procedencia |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | dueño | | | | | | | | | | real |
| 2 | dueño | | | | | | | | | | real |
| 3 | dueño | | | | | | | | | | real |
| — | The Parking (no cuenta para el umbral) | | | | | | | | | | real |

**Acepta** = dice sí de forma explícita a probarla en un parqueadero, sin condiciones.

**Cambia el mecanismo** = la condición quita o altera alguna parte de la propuesta (por ejemplo, cobrar
también el recargo, o solo 3 días en vez de 15).

## Consolidado

- Dueños que aceptan: __ de 3
- ¿Al menos uno de los que aceptan tiene lista de espera? sí / no

| Resultado | Regla |
|---|---|
| `continue` | al menos 2 de 3 dueños aceptan **y** al menos uno de ellos tiene lista de espera |
| `change` | aceptan solo con una condición que cambia el mecanismo. Esa versión necesita su propia prueba |
| `discard` | 0 o 1 dueño acepta, **o** ninguno de los que aceptan tiene lista de espera |

Resultado: ______
