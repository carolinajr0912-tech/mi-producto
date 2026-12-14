# T1 · Hoja de captura (grupo A)

Un solo ciclo de corte. Procedencia: `real` (mensualistas de The Parking del segmento, asignados al azar
al grupo A). Los números de envío los reporta The Parking; los demás salen de los registros de Flypass
con `grupo=A` y `origen=mensualidad`.

| Dato | Quién lo reporta | Valor |
|---|---|---|
| Fecha de envío | The Parking | |
| Fecha de corte | The Parking | |
| Canal (correo / WhatsApp) | The Parking | |
| Mensajes enviados | The Parking | |
| **Mensajes entregados** | The Parking | |
| Clics (visitas a la página de oferta con `grupo=A`) | Flypass | |
| Registros iniciados (onboarding con `grupo=A`) | Flypass | |
| **Registros con medio de pago** (`grupo=A`) | Flypass | |
| Registros con medio de pago que marcaron la casilla (`cobro_auto=si`) | Flypass | |
| Fecha de cierre de la ventana (día del corte) | Flypass | |
| Fecha de consolidación (una semana después) | Flypass | |

## Cálculo

- **Tasa de registro** = registros con medio de pago ÷ mensajes entregados = ____ %
- **Casilla de cobro automático** (descriptivo, sin umbral) = registros que marcaron la casilla ÷
  registros con medio de pago = ____ %

## Resultado

| Resultado | Regla |
|---|---|
| `inconclusive` | menos de 100 mensajes entregados |
| `continue` | tasa de registro ≥ 15 % |
| `change` | tasa de registro entre 5 % y menos de 15 %. Otro canal o mensaje, o solo parqueaderos con lista de espera, es una versión nueva con su propia prueba |
| `discard` | tasa de registro < 5 % |

Resultado: ______
