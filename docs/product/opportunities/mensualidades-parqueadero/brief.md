---
slug: mensualidades-parqueadero
status: framed
created: 2026-12-08 13:32
version: 2 (2026-12-10) · la V1 está en el commit e545239
source: Actividades para entrega/Oportunidad/Oportunidad mensualidades parking.docx
solutions: docs/product/opportunities/mensualidades-parqueadero/solutions.md
---

# Oportunidad — Mensualistas que se atrasan en el pago y arriesgan su cupo

> Llegó como: "Captar nuevos usuarios en parqueaderos Flypass, a través de la incorporación del pago de
> mensualidades a través de Flypass." En esa frase, "captar nuevos usuarios" es el resultado de negocio y
> "pago de mensualidades vía Flypass" es una solución. Esa solución ya compitió con otras: ver
> [solutions.md](solutions.md).

## Enunciado

Los profesionales que pagan **ellos mismos**, sin descuento de nómina, la mensualidad de un parqueadero
comercial o de terceros cerca de su trabajo se atrasan en el pago. Las causas son el horario de la
taquilla, la ausencia por viajes o picos de trabajo y la falta de liquidez el día del corte; el olvido
pesa menos. Donde el cupo es escaso (hubo lista de espera), el atraso les cuesta recargo, bloqueo en la
talanquera o la pérdida de un cupo del que dependen a diario.

*V1 decía:* "…olvidan pagarla a tiempo y arriesgan perder un cupo escaso". Se cambió porque las
entrevistas reales muestran el olvido en 2 de 7 atrasos comerciales y descartan el dolor en quien paga
por nómina ([2026-12-10-1837](../../evidence/insights/2026-12-10-1837-entrevistas-mensualidades.md),
`real`).

**Por qué ahora:** Flypass ya está habilitado con 13 integradores tecnológicos. Uno de ellos, The
Parking, gestiona más de 1.000 mensualidades y sería el integrador del MVP. Hoy el producto solo cubre
el pago por uso, así que este segmento no es usuario de Flypass.

## Segmento y personas

**Segmento:** profesionales que pagan ellos mismos (sin nómina) la mensualidad de un parqueadero
comercial o de terceros cerca de su trabajo y hoy no usan Flypass. El dolor se concentra donde el cupo es
escaso.

| Persona | Tipo | ¿Sufre el problema? |
|---|---|---|
| Jorge Iván Mejía *(derivada, datos sintéticos, baja confianza)* | primary de esta oportunidad | Sí. Paga en taquilla y se atrasa por el horario, no por olvido; le cobran recargo |
| Andrés Felipe Restrepo | primary del pago por uso, no de esta oportunidad | No. Paga por uso en centros comerciales |
| Gloria Inés Cárdenas | secondary | No. Parquea ocasionalmente en clínicas |
| Carlos Mario Ospina | tertiary | No lo sufre, pero responde la viabilidad: decide si el integrador construye la integración |
| Paola Andrea Gutiérrez | negative | No. Flota empresarial, fuera de alcance |
| Sandra Milena Toro *(derivada, datos sintéticos, baja confianza)* | negative para esta oportunidad | No. Se la descuentan por nómina, "se cobra sola" |

**Persona por rehacer:** Jorge Iván Mejía se derivó de la encuesta sintética v2. Ahora hay 12
entrevistas reales, suficientes para rederivarla con `/derive-personas`. Las entrevistas sugieren que el
primary real tiene dos caras: quien paga en taquilla atado a su horario, y quien paga por link y se
bloquea cuando está ausente.

## Señales

| Señal | Procedencia | Fuente |
|---|---|---|
| The Parking gestiona más de 1.000 mensualidades (1 de 13 integradores habilitados) | anecdótica | Conversaciones informales con colaboradores de The Parking, sin registro |
| La mensualidad es un recurso escaso: si no se paga a tiempo se puede perder | anecdótica | Conversaciones informales con usuarios y con The Parking, sin registro |
| Los mensualistas suelen olvidar el pago | anecdótica · debilitada | Conversaciones informales, sin registro. En las entrevistas reales el olvido explica 2 de 7 atrasos |
| Tiquete promedio por uso $8.500 vs. mensualidad $210.000 | anecdótica | Conversaciones informales con colaboradores de The Parking, sin registro |
| 7 de 10 mensualistas comerciales pagaron tarde en 12 meses. Causas: liquidez 3, olvido 2, paga cuando usa el cupo 1, cambio de cuenta del operador 1 | `real` | [2026-12-10-1837](../../evidence/insights/2026-12-10-1837-entrevistas-mensualidades.md) |
| Los 4 que esperaron 3 meses o más por el cupo tuvieron consecuencia (recargo, bloqueo o pérdida) y temen volver a la lista; ninguno de los 4 sin lista teme perderlo | `real` | ídem |
| Los 2 bloqueados en la talanquera pidieron dejar la tarjeta inscrita y The Parking les dijo que su sistema no lo permite | `real` | ídem |
| 5 de 12 rechazan el cobro automático o lo aceptan con condiciones (aviso previo, fecha, pausa) | `real` | ídem |
| Los institucionales con nómina no tienen dolor de pago | `real` + `secondary` | ídem · [investigación](../../evidence/research/2026-12-08-1428-investigacion-mercado-flypass.md) |
| La causa principal de atraso es no poder ir a la taquilla en su horario (8 de 13) | `synthetic` | [2026-12-09-1923](../../evidence/insights/2026-12-09-1923-encuesta-v2-mensualidades.md). Direccional: hay que confirmarlo con la encuesta real |

> Las conversaciones informales no tienen registro (revisión 2026-12-08) y valen como anécdota. Las 12
> entrevistas son reales; la PM confirmó su procedencia el 2026-12-10. La encuesta sigue siendo de
> ensayo.

## Resultado de negocio

Modo `commercial`. **Adquisición:** nuevos usuarios activados (onboarding completo y medio de pago
registrado) que llegan a Flypass por la mensualidad. El ingreso por comisión sobre un tiquete de
$210.000 es secundario.

## Restricciones (hechos, no decisiones de solución)

- Presupuesto máximo: COP $30 M.
- Implementación en un mes.
- MVP con un solo integrador: The Parking.
- En algunos casos hay que negociar con el cliente o aliado (dueño del parqueadero) para que acepte el
  pago de la mensualidad.
- Conciliaciones diarias; el estado de pago del usuario debe actualizarse el mismo día.
- Límites: facilidad de uso, accesibilidad, privacidad, seguridad financiera y facturación electrónica
  garantizada al usuario.
- El producto exige saldo en la cuenta Flypass (overview).
- Hoy el sistema de The Parking no permite dejar una tarjeta inscrita para el cobro de la mensualidad
  (entrevistas, `real`, según lo que The Parking les dijo a los usuarios).

## Creencias (registradas en `overview.md`)

- [opportunity: mensualidades-parqueadero] [viability] Los 13 integradores habilitados gestionan en
  conjunto ≥ 5.000 mensualidades.
- [product] [viability] Una parte relevante de quienes pagan mensualidad de parqueadero pagaría a través
  de Flypass un plan mensual que incluya una comisión… *(creencia de producto ya registrada)*
- [opportunity: mensualidades-parqueadero] [value] Los profesionales que pagan mensualidad en el
  parqueadero de su trabajo han pagado tarde o temido perder su cupo por olvido… *(creencia 3, `weakened`)*
- [opportunity: mensualidades-parqueadero] [value] Los profesionales que pagan mensualidad en un
  parqueadero comercial o de terceros cerca de su trabajo (sin descuento por nómina) han pagado tarde o
  temido perder su cupo por olvido… *(creencia 4, `weakened` en el mecanismo del olvido; el dolor se
  sostiene)*
- [opportunity: mensualidades-parqueadero] [viability] The Parking y los dueños de los parqueaderos
  aceptan recibir la mensualidad vía Flypass con conciliación diaria y estado de pago actualizado el
  mismo día.

Las creencias de cada alternativa (`[feature: …]`) viven en [solutions.md](solutions.md) y en el overview.

## Agenda de investigación

| Creencia | Instrumento más barato | Decisión que desbloquea | Para cuándo |
|---|---|---|---|
| Tamaño de mercado ≥ 5.000 | `/research-market` y consulta directa a los 12 integradores restantes por su número de mensualidades | Invertir más allá del MVP o quedarse en The Parking | 2026-12-15 |
| Aceptación de The Parking y dueños | Conversación con The Parking y 2–3 dueños de su cartera: conciliación diaria, quién absorbe la comisión, días de gracia (A2) y no bloquear al vencido (A4) | Si el MVP es viable operativamente en el mes, y si A2 y A4 siguen en pie | 2026-12-15 |
| Proporción de parqueaderos con lista de espera | Pedirle a The Parking cuántos de sus parqueaderos tienen lista de espera y cuántos mensualistas hay en ellos | Dónde empezar el MVP y cuánto vale A4 | 2026-12-15 |
| Factibilidad de A1: pago manual y automático en un solo desarrollo, con cargo a tarjeta de crédito | Consulta con tecnología de Flypass y de The Parking | Si A1 sale completa o primero en manual | 2026-12-15 |
| Valor: el riesgo de atraso motiva registrarse en Flypass | Entrevistas reales hechas (12). Falta la encuesta real a mensualistas de The Parking; el registro se prueba en los tests de solución | Qué alternativa sigue a spec | 2026-12-18 |
| Pagarían con comisión | La misma encuesta, con disposición a pagar con montos concretos | Modelo de comisión y precio de la mensualidad vía Flypass | 2026-12-18 |

## Ideas candidatas

Ya se exploraron en [solutions.md](solutions.md) (ronda 2026-12-10):

- Pagar la mensualidad del parqueadero a través de Flypass: **`chosen`** para testeo, como A1
  `pago-mensualidad-app`.
- Débito automático mensual con cargo a la cuenta Flypass: **`chosen`** para testeo, fusionado en A1
  como cobro automático opcional.

Otras alternativas que compiten en el mismo testeo: A2 política del operador, A3 recordatorio antes del
corte, A4 red de seguridad en la talanquera.

**Posible oportunidad nueva:** recibir a tiempo la factura electrónica a nombre del NIT de la empresa
(6 de 12 en las entrevistas reales, 4 con pérdidas concretas). Es otro problema; requiere su propio
`/frame-opportunity`.

## Cambios en la V2 (2026-12-10)

- El enunciado y el título pasan de "olvidan pagar" a "se atrasan en el pago": horario, ausencia y
  liquidez, con el riesgo concentrado donde hubo lista de espera. El segmento queda acotado a quien paga
  él mismo, sin nómina.
- El `status:` pasa de `framing` (no válido) a `framed`.
- Se agregan las señales de las 12 entrevistas reales y la restricción de la tarjeta inscrita.
- Las creencias 3 y 4 quedan marcadas como `weakened` (ver overview).
- La agenda suma tres filas (lista de espera, factibilidad de A1, preguntas de A2 y A4 a The Parking) y
  actualiza la fila de valor.
- Las ideas candidatas quedan resueltas con enlace a `solutions.md`, y la factura con NIT queda como
  posible oportunidad nueva.
- La ruta del documento fuente se actualiza a `Actividades para entrega/`.
