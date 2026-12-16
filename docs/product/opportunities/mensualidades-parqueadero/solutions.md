---
created: 2026-12-10 19:46
opportunity: mensualidades-parqueadero
status: testing-several
chosen: pago-mensualidad-app, politica-operador-pago-flexible, recordatorio-corte, red-seguridad-talanquera
tests: docs/product/opportunities/mensualidades-parqueadero/solution-tests.md
---

# Soluciones para: Mensualistas que se atrasan en el pago y arriesgan su cupo

> Ronda 2026-12-10. La decisión fue llevar las cuatro alternativas a testeo. La recomendación era otra;
> ver *Decisión* y `corrections.md`.

## Qué dice hoy la evidencia

- **El dolor existe en el mensualista comercial que paga él mismo, pero la causa casi nunca es el olvido.**
  En las 12 entrevistas reales, de 7 atrasos comerciales, 3 fueron por liquidez, 2 por olvido, 1 porque
  la persona decide pagar cuando usa el cupo y 1 por un cambio de cuenta del operador
  ([2026-12-10-1837](../../evidence/insights/2026-12-10-1837-entrevistas-mensualidades.md), `real`).
  En la encuesta, la causa principal es no poder ir a la taquilla en su horario: 8 de 13 atrasos
  ([2026-12-09-1923](../../evidence/insights/2026-12-09-1923-encuesta-v2-mensualidades.md), `synthetic`).
- **El riesgo de perder el cupo solo duele donde hubo lista de espera.** Los 4 que esperaron 3 meses o
  más tuvieron una consecuencia y tienen miedo; ninguno de los 4 que no esperaron teme perder el cupo
  (`real`).
- **Creencia 3** (mensualistas del lugar de trabajo, incluida la nómina): `weakened`. Los institucionales
  no tienen dolor de pago (`real` + `secondary`).
- **Creencia 4** (comerciales sin nómina, riesgo por olvido): el dolor se sostiene, pero el mecanismo del
  olvido queda débil (2 de 7, `real`). Que el riesgo baste para registrarse en Flypass sigue sin probarse.
- **Abiertas:** el tamaño de mercado (creencia 1) y si The Parking acepta conciliar a diario (creencia 6).
  Ninguna tiene artefacto todavía.

## Línea base: lo que la gente hace hoy

Según las entrevistas reales ([2026-12-10-1837](../../evidence/insights/2026-12-10-1837-entrevistas-mensualidades.md)),
la gente paga como el operador le permite: por link del correo, por transferencia mandando el
comprobante por correo o WhatsApp, en taquilla, o con un QR de Nequi en la caseta. Se protegen de tres
maneras:

- **Un aviso humano:** el portero, el vigilante o el de la taquilla avisa después del corte y perdona el
  recargo. Nadie con ese aviso fue bloqueado.
- **La tarjeta de crédito como colchón:** 3 de 12 pagan con tarjeta de crédito para no depender de la
  quincena.
- **La transferencia programada por su cuenta:** Adriana, sin atrasos.

Cuando nada de eso funciona, absorben el recargo (entre $15k y $25k), el bloqueo en la talanquera o la
vuelta a la lista de espera, que es lo más caro: a Mauricio le costó casi $300k al mes en tarifa por
horas. Esta es la vara que cualquier alternativa tiene que superar.

## Alternativas

### A1. Pagar la mensualidad en la app Flypass, manual o automática (`pago-mensualidad-app`)

El mensualista paga desde la app Flypass a cualquier hora, y también puede pagar otra persona por él,
como una asistente. Si quiere, marca una casilla para que el cobro se haga solo cada mes, con aviso
previo. The Parking actualiza el estado del cupo el mismo día. El pago manual ataca el horario de la
taquilla; el automático ataca la ausencia, el olvido y, si cobra a tarjeta de crédito, la liquidez.
Persona: **Jorge Iván Mejía** (primary). Reemplaza la taquilla, el link mensual y la transferencia con
comprobante.

*Fusión:* incluye el "débito automático mensual con cargo a la cuenta Flypass", que era la segunda idea
aparcada del brief. Se fusionó a pedido de la PM porque es el mismo desarrollo con una casilla más.

### A2. Política del operador: pago fuera de taquilla y días de gracia (`politica-operador-pago-flexible`)

No es software nuevo. The Parking y los dueños aceptan transferencia o QR fuera del horario de la
taquilla, formalizan el aviso por WhatsApp unos días antes del corte y dan unos días de gracia antes del
recargo o el bloqueo. Ataca el horario y la consecuencia del atraso. Persona: Jorge Iván; quien decide es
**Carlos Mario Ospina** (tertiary). Reemplaza la tolerancia informal del portero. No trae usuarios a
Flypass: sirve para medir si el problema se resuelve sin Flypass.

### A3. Recordatorio de Flypass antes del corte (`recordatorio-corte`)

Es lo más pequeño que podría funcionar. Flypass manda un push o un WhatsApp días antes del vencimiento,
con el medio de pago que el operador ya tiene. Flypass no cobra nada. Ataca la ausencia y la saturación
de quien paga por link: el email no funciona como aviso. Persona: Jorge Iván, sobre todo quien paga por
link. Reemplaza el aviso humano, que es frágil.

### A4. Red de seguridad en la talanquera (`red-seguridad-talanquera`)

Si la mensualidad está vencida, la placa o el tag de Flypass no se bloquea: se cobra el uso, o la
mensualidad prorrateada, a la cuenta Flypass hasta que la persona se ponga al día. Ataca la consecuencia
(bloqueo, recargo y vergüenza frente al jefe o al cliente), no la causa. Persona: Jorge Iván, en
parqueaderos con lista de espera. Reemplaza el bloqueo y la negociación en portería.

## Comparación

| Alternativa | Deseable | Factible | Viable (adquisición) | Creencia más riesgosa |
|---|---|---|---|---|
| A1 `pago-mensualidad-app` | `mixed`: pain evidenced, relief not tested. Cubre el horario de la taquilla (8 de 13, encuesta, `synthetic`; 2 de 3 de taquilla pagaron tarde, entrevistas, `real`) y la ausencia o el olvido. Los 2 bloqueados pidieron dejar la tarjeta inscrita y el operador se la negó (`real`). Es lo más cercano a una reacción a la solución, pero fue un pedido, no una reacción. Que el automático sea opcional respeta a los 5 de 12 que lo rechazan o lo condicionan (`real`). T1 ([solution-tests](solution-tests.md), `real`): 15 de 113 (13,3 %) se registraron con medio de pago ante la oferta; no llega al 15 % | `to check with tech`. La PM lo considera un mismo desarrollo con una casilla, pero tecnología no lo ha confirmado. El cobro automático choca con el saldo prepagado que exige el producto ([overview](../../overview.md)); cobrar a tarjeta de crédito no está confirmado. Encaja con lo que exige el brief: un solo integrador, conciliación diaria y estado actualizado el mismo día | `mixed`. Cada pago exige registrarse y dejar un medio de pago, que es la activación que se busca ([overview](../../overview.md)). Tomás y Ricardo ya pagan por comodidad; Gustavo rechaza lo automático (`real`). El débito de $9.900 convenció a 0 de 7 atrasados sin tag (`synthetic`) | De los mensualistas de The Parking que pagan en taquilla o por link y no tienen Flypass, al menos el 15 % se registra y paga una mensualidad por la app cuando se le ofrece |
| A2 `politica-operador-pago-flexible` | `mixed`: iguala la línea base, el aviso humano con el que nadie fue bloqueado (`real`). No resuelve la liquidez (3 de 7, `real`) | `unknown`: depende de que los dueños acepten; el brief dice que en algunos casos hay que negociar | `weak`: no trae usuarios a Flypass | Si el operador acepta pagos fuera de taquilla y da días de gracia, los atrasos con recargo o bloqueo no caen de forma visible frente a hoy. Si la creencia es falsa y sí caen, el problema se resuelve sin Flypass |
| A3 `recordatorio-corte` | `weak`: el olvido explica 2 de 7 atrasos reales y no abre la taquilla ni resuelve la liquidez. Ricardo pide "un mensaje el cuatro" e Isabel pide WhatsApp (`real`) | `mixed`: es lo más simple, pero necesita que The Parking comparta mensualistas y fechas de corte (`assumption`) | `weak`: sin pago no hay medio de pago que dejar, así que la activación queda floja (`assumption`) | Los mensualistas sin Flypass se registran en Flypass para recibir un recordatorio del corte |
| A4 `red-seguridad-talanquera` | `mixed`: pain evidenced, relief not tested. 4 de 4 con lista de espera de 3 meses o más tuvieron consecuencia y miedo (`real`). Pero el recargo es la consecuencia más común (5 de 13, `synthetic`), no el bloqueo | `to check with tech`. El cobro por uso a la salida ya existe ([overview](../../overview.md)); reconocer al mensualista vencido y prorratear no | `mixed`: para tener la red hay que activar la cuenta, pero solo pesa en parqueaderos con lista de espera, cuya proporción se desconoce | Los dueños aceptan no bloquear al mensualista vencido y cobrarle por uso vía Flypass, aunque el bloqueo sea hoy su herramienta de cobro |

Ninguna celda de valor pasa de `mixed`: toda la evidencia trata del problema, y nadie ha reaccionado
todavía a una de estas soluciones. A1, A2 y A4 dependen además de la creencia 6 del overview, que The
Parking acepte conciliar a diario.

## Decisión

**Recomendación de la IA:** testear A1, o A1 y A4 en paralelo. A1 ataca las dos causas principales
(taquilla y ausencia), cada pago es una activación y es la que mejor encaja con un mes, $30 M y un solo
integrador. A4 se diferencia en parqueaderos con lista de espera.

**Decisión de la PM (2026-12-10):** testear las cuatro alternativas antes de elegir. No se descarta
ninguna. La diferencia con la recomendación queda en `corrections.md`.

Antes, la PM fusionó dos alternativas: el pago en la app y el débito automático. La IA había propuesto
mantenerlas separadas porque la evidencia separa a quienes aceptan el cobro automático de quienes lo
rechazan. También queda en `corrections.md`.

## Qué hay que testear

Diseñado el 2026-12-14 en [solution-tests.md](solution-tests.md): T1 (A1, puerta falsa), T2 (A3, puerta
falsa en el mismo envío), T3 (A2, conversación con The Parking y los dueños; prueba la viabilidad antes
que el valor), T4 (A4, conversación con los dueños) y T5 (A1, consulta técnica de alcance). El
2026-12-16 se agregó T6 (A1 en su versión cambiada: puerta falsa solo en parqueaderos con lista de
espera, con paso del computador al celular).

## Propuestas de valor

### A1 — Pagar la mensualidad en la app Flypass, manual o automática

- **Dolor que alivia:** tener que bajar a la taquilla en su horario ("no hay forma de pagar por fuera
  del horario", R040, `synthetic`). Bloquearse en la talanquera por un pago tardío mientras viaja (Tomás,
  Ricardo, `real`).
- **Ganancia que crea:** paga desde el celular cuando quiere, o lo deja automático, y el cupo queda al
  día ese mismo día.
- **Qué reemplaza:** la taquilla, el link del correo y la transferencia con comprobante. Se cambiaría
  porque no depende de un horario ni de que alguien confirme el comprobante.
- **Lo que deliberadamente no hace:** no cambia la tarifa, el formato ni la fecha de corte del
  parqueadero; no ofrece pausas, paquetes de días ni pago por quincena; no resuelve la factura con NIT;
  no impone el cobro automático.

### A2 — Política del operador

- **Dolor que alivia:** el horario de la taquilla y el recargo inmediato.
- **Ganancia que crea:** puede pagar por transferencia a cualquier hora y tiene unos días de margen antes
  de una sanción.
- **Qué reemplaza:** la tolerancia informal del portero. Se cambiaría porque la vuelve regla y deja de
  depender de una persona.
- **Lo que deliberadamente no hace:** no involucra a Flypass ni construye software.

### A3 — Recordatorio antes del corte

- **Dolor que alivia:** enterarse tarde porque el correo se pierde entre promociones (Tomás, `real`).
- **Ganancia que crea:** un aviso en el celular días antes del corte, en el canal que sí mira.
- **Qué reemplaza:** el aviso humano, que es frágil. Se cambiaría porque no depende de que el portero se
  acuerde.
- **Lo que deliberadamente no hace:** no cobra ni procesa el pago.

### A4 — Red de seguridad en la talanquera

- **Dolor que alivia:** el bloqueo en la talanquera y el miedo a volver a la lista de espera (Laura,
  Mauricio, `real`).
- **Ganancia que crea:** nunca se queda atrapado a la salida; si se atrasa, paga por uso hasta ponerse al
  día.
- **Qué reemplaza:** el bloqueo y la negociación en portería. Se cambiaría porque convierte una sanción
  en un cobro conocido.
- **Lo que deliberadamente no hace:** no paga la mensualidad ni evita el atraso.

## Creencias

De la oportunidad (registradas en el overview):

- [opportunity: mensualidades-parqueadero] [value] Los profesionales que pagan mensualidad en un
  parqueadero comercial o de terceros cerca de su trabajo (sin descuento por nómina)… *(creencia 4)*
- [opportunity: mensualidades-parqueadero] [viability] The Parking y los dueños de los parqueaderos
  aceptan recibir la mensualidad vía Flypass con conciliación diaria… *(creencia 6)*

Propuestas por esta exploración (registradas en el overview V2):

- [feature: pago-mensualidad-app] [value] Al menos el 15 % de los mensualistas de The Parking que pagan
  en taquilla o por link y no tienen Flypass se registra y paga una mensualidad por la app cuando se le
  ofrece.
- [feature: pago-mensualidad-app] [feasibility] El pago manual y el cobro automático opcional, con cargo
  a tarjeta de crédito además del saldo, se construyen como un solo desarrollo dentro de un mes y $30 M.
- [feature: politica-operador-pago-flexible] [value] Con pago fuera de taquilla y días de gracia, los
  atrasos con recargo o bloqueo no caen de forma visible frente a hoy.
- [feature: recordatorio-corte] [value] Los mensualistas sin Flypass se registran en Flypass para
  recibir un recordatorio del corte.
- [feature: red-seguridad-talanquera] [viability] Los dueños de los parqueaderos de The Parking aceptan
  no bloquear al mensualista vencido y cobrarle por uso vía Flypass.

## Descartadas o aparcadas

- **Débito automático mensual como alternativa propia:** fusionado en A1 como opción. No se descarta.
- **Factura electrónica a nombre del NIT de la empresa:** queda aparcada como posible oportunidad nueva,
  no como alternativa de esta, porque ataca otro problema: el reembolso, no pagar a tiempo. Es el
  hallazgo más repetido en las entrevistas reales (6 de 12, 4 con pérdidas concretas). La traería de
  vuelta un `/frame-opportunity` propio.

## Resultado

- **A1 `pago-mensualidad-app`:** `chosen`, sigue en prueba en una versión cambiada. T1 `failed`
  (13,3 % < 15 %) → `change`: solo parqueaderos con lista de espera y flujo que funcione desde el
  computador, con su propia prueba: T6, diseñada el 2026-12-16. Ver [solution-tests](solution-tests.md)
  (2027-01-06).
- **A2, A3, A4:** sin resultado; T2, T3 y T4 no han corrido.
