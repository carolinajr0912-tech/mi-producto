# T2 · Hoja de captura (grupo B)

El mismo ciclo de corte que T1. Procedencia: `real` (mensualistas del segmento, asignados al azar al
grupo B). Los números de envío los reporta The Parking; los demás salen de los registros de Flypass con
`grupo=B` y `origen=mensualidad`.

| Dato | Quién lo reporta | Valor |
|---|---|---|
| Fecha de envío | The Parking | |
| Fecha de corte | The Parking | |
| Canal (correo / WhatsApp) | The Parking | |
| Mensajes enviados | The Parking | |
| **Mensajes entregados** | The Parking | |
| Clics (visitas a la página de oferta con `grupo=B`) | Flypass | |
| Registros iniciados (onboarding con `grupo=B`) | Flypass | |
| **Registros con medio de pago** (`grupo=B`) | Flypass | |
| Fecha de cierre de la ventana (día del corte) | Flypass | |
| Fecha de consolidación (una semana después) | Flypass | |

## Cálculo

- **Tasa de registro T2** = registros con medio de pago ÷ mensajes entregados = ____ %
- **Tasa de registro T1** (de la [hoja de T1](../t1-pago-mensualidad-app/hoja-captura.md)) = ____ %
- **Diferencia T1 − T2** = ____ puntos

## Resultado

| Resultado | Regla |
|---|---|
| `inconclusive` | menos de 100 mensajes entregados |
| `continue` | tasa de registro ≥ 15 % |
| `change` | tasa de registro entre 5 % y menos de 15 % |
| `discard` | tasa de registro < 5 % |

**Además:** si T1 y T2 pasan y T2 queda a 3 puntos o menos de T1, A3 sigue como la versión mínima de A1.
¿Se cumple? sí / no

Resultado: ______
