# T6 · Hoja de captura

Uno o dos ciclos de corte, hasta llegar a 100 mensajes entregados. Procedencia: `real` (mensualistas de
The Parking del segmento, en parqueaderos con lista de espera que no estuvieron en T1). Los números de
envío los reporta The Parking; los demás salen de los registros de Flypass con `grupo=T6` y
`origen=mensualidad`.

## Envío, por parqueadero

| Parqueadero | Canal | Fecha de envío | Fecha de corte | Enviados | **Entregados** |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| **Total** | | | | | |

## Registros, una fila por visitante de la página

| id | parqueadero | `dispositivo` (computador / celular) | `paso_al_celular` (sí / no / no aplica) | visita | registro iniciado | registro con medio de pago | `cuenta_nueva` (sí / no) | `cobro_auto` (sí / no) | `ayuda_taquilla` (sí / no) | notas |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |

- `dispositivo`: dónde abrió por primera vez la página de oferta.
- `paso_al_celular`: si abrió en el computador, si después llegó al onboarding desde el celular con el
  link del QR o del mensaje (`desde=computador`).
- `cuenta_nueva`: lo marca el onboarding para **cada** registro, no a mano.
- `ayuda_taquilla`: sí cuando The Parking o el chat de soporte reportan que un cajero o portero le ayudó.

## Qué cuenta

Cuenta un registro solo si cumple las tres cosas: tiene medio de pago, la cuenta es nueva
(`cuenta_nueva=si`) y el medio de pago se registró **antes** del final del día de corte. No cuenta quien
dice no ser mensualista (por ejemplo, un link reenviado).

## Cálculo

- **Tasa de registro** = registros que cuentan ÷ mensajes entregados = ____ %
- **Tasa sin ayuda en taquilla** = registros que cuentan con `ayuda_taquilla=no` ÷ mensajes entregados
  = ____ %
- Descriptivo, sin umbral:
  - **Paso al celular** = visitas desde el computador que terminan el registro con medio de pago ÷
    visitas desde el computador = ____ %
  - **Casilla de cobro automático** = registros que cuentan con `cobro_auto=si` ÷ registros que cuentan
    = ____ %

## Resultado

Si hubo ayuda en taquilla, el resultado se lee con las dos tasas. Cuando quedan en lados distintos del
umbral, se anotan ambas y la decisión sale de la tasa sin ayuda.

| Resultado | Regla |
|---|---|
| `inconclusive` | menos de 100 mensajes entregados |
| `continue` | tasa de registro ≥ 15 % |
| `change` | tasa de registro entre 5 % y menos de 15 %. Por ejemplo, la ayuda en taquilla como versión nueva, con su propia prueba |
| `discard` | tasa de registro < 5 % |

Resultado: ______
