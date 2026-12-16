# Pagar la mensualidad desde la app Flypass, en parqueaderos con lista de espera
created: 2026-12-16 15:08

> **Borrador.** Se escribe antes de tener resultado de la versión que describe: T6 y T5 no han corrido.
> La creencia más riesgosa está sin probar (`not tested (declared)`), por decisión de la PM del
> 2026-12-16. Ver *Probado antes de la spec*.

## Problema

Los mensualistas que pagan ellos mismos un parqueadero comercial se atrasan por el horario de la
taquilla, por estar ausentes o por falta de liquidez el día del corte. Donde el cupo costó meses de lista
de espera, el atraso se paga caro: recargo, bloqueo en la talanquera o la pérdida del cupo, y volver a la
tarifa por horas cuesta más que la mensualidad. Hoy el parqueadero solo cobra en taquilla, por link o por
transferencia con comprobante, y el sistema de The Parking no deja inscribir una tarjeta. Flypass solo
cobra el uso por horas, así que este segmento no es usuario de Flypass.

> Evidencia: "Me dio un poquito de miedo, la verdad, porque ese cupo me costó tres meses conseguirlo." —
> Laura Pineda, [2026-12-10-1837](../../evidence/insights/2026-12-10-1837-entrevistas-mensualidades.md)
> (`real`). Los 4 mensualistas con lista de espera de 3 meses o más tuvieron una consecuencia y temen
> perder el cupo; ninguno de los 4 sin lista lo teme.
>
> Evidencia: los dos bloqueados en la talanquera (Tomás Villegas, Ricardo Londoño) pidieron dejar la
> tarjeta inscrita y The Parking les dijo que su sistema no lo permite — mismo archivo (`real`).
>
> Evidencia: "la taquilla cierra a las 5:30 y yo salgo a las 6, me toca escaparme o ir el sabado
> temprano" — R002, [2026-12-09-1923](../../evidence/insights/2026-12-09-1923-encuesta-v2-mensualidades.md)
> (`synthetic`, direccional).

**Por qué ahora:** T1 mostró que la oferta funciona mejor donde hubo lista de espera (17,5 % frente a 8 %
sin lista, dato descriptivo) y Flypass ya está habilitado con The Parking, que gestiona más de 1.000
mensualidades.

Oportunidad: [brief](../../opportunities/mensualidades-parqueadero/brief.md) · Propuesta de valor:
[A1 en solutions.md](../../opportunities/mensualidades-parqueadero/solutions.md#a1--pagar-la-mensualidad-en-la-app-flypass-manual-o-automática)

## Para quién

- **Jorge Iván Mejía** (primary) — paga él mismo la mensualidad de un parqueadero comercial y se atrasa
  por el horario de la taquilla, no por olvido. *Persona derivada de datos sintéticos, baja confianza;
  el recorrido se apoya en las 12 entrevistas reales (Laura, Tomás, Ricardo, Mauricio: los cuatro con
  lista de espera).*
- **Carlos Mario Ospina** (tertiary) — gerente del integrador; no usa la función, pero de él depende la
  conciliación diaria.
- **No es para:** quienes pagan por nómina (Sandra Milena Toro), flotas empresariales (Paola Andrea
  Gutiérrez) ni mensualistas de parqueaderos sin lista de espera, en esta versión.

## Recorrido del usuario

Los pasos 1 a 3 se observaron en T1 (`real`). Del paso 4 en adelante el recorrido es **supuesto**: nadie
ha pagado todavía una mensualidad por la app.

1. **Disparador** — faltan unos 5 días para el corte. Jorge Iván recibe un WhatsApp o un correo de su
   parqueadero: "Tu mensualidad vence el [fecha]. Págala desde la app Flypass, a cualquier hora y sin ir
   a la taquilla." (El correo solo no basta como aviso: a Tomás le llega entre promociones.)
2. **Abre el link** — si está en el celular, ve la oferta. Si está en el computador, la página le
   muestra un QR y le ofrece enviarse el link por WhatsApp o SMS para seguir en el celular. *(En T1, dos
   personas se frenaron en el computador porque la página solo pedía bajar la app.)*
3. **Crea su cuenta Flypass** — hace el onboarding real: registro, verificación de identidad y medio de
   pago para el saldo. *(En T1 se perdieron 4 personas en estos pasos: 1 en la verificación y 3 en el
   medio de pago.)*
4. **Ve su mensualidad** — la app le muestra su parqueadero, su placa, el valor, la fecha de corte, la
   comisión de $9.900 y el total.
5. **Paga, o deja el cobro automático** — paga ahora con el saldo, a cualquier hora. Si quiere, activa el
   cobro automático: cada mes recibe un aviso unos días antes y el cobro sale del saldo.
6. **Recibe la confirmación y sus facturas** — el pago queda confirmado en la app y en máximo 10 minutos
   le llegan al correo las dos facturas electrónicas a su nombre: la de la mensualidad y la de la
   comisión. Es lo mismo que Flypass ya garantiza en el pago por uso.
7. **Resultado** — ese mismo día el parqueadero lo tiene al día. Jorge Iván entra sin bloqueo y no tuvo
   que escaparse del trabajo ni ir el sábado a la taquilla. Aquí aterriza el valor.

## Historias de usuario críticas

### Llegar desde el mensaje del parqueadero y quedar con la cuenta lista

Como Jorge Iván, quiero abrir el link del mensaje de mi parqueadero desde el celular o el computador y
crear mi cuenta Flypass, para poder pagar la mensualidad sin ir a la taquilla.

Criterios de aceptación:
- [ ] La oferta solo llega a mensualistas de parqueaderos marcados con lista de espera.
- [ ] El link abre una página con el nombre del parqueadero; The Parking no aparece ante el mensualista.
- [ ] En el computador no hay registro web: la página muestra un QR y permite enviar el link por WhatsApp
      o SMS; el link enviado abre la misma oferta en el celular.
- [ ] Al terminar el onboarding, la cuenta queda vinculada a la mensualidad de ese parqueadero y esa placa
      sin que el usuario la busque.
- [ ] Caso borde: si la placa no aparece como mensualista de ese parqueadero, la app lo dice y le indica
      que hable con el parqueadero; no ofrece el pago.
- [ ] Caso borde: si ya tenía cuenta Flypass, entra con su cuenta y ve la mensualidad, sin crear otra.

Trazabilidad: T1 en [solution-tests](../../opportunities/mensualidades-parqueadero/solution-tests.md)
(fricción en el computador, `real`); diseño de T6.

### Pagar la mensualidad desde la app

Como Jorge Iván, quiero pagar mi mensualidad desde la app a cualquier hora, para no depender del horario
de la taquilla.

Criterios de aceptación:
- [ ] Antes de pagar, la app muestra el parqueadero, la placa, el período, el valor de la mensualidad, la
      comisión de $9.900 y el total.
- [ ] El pago se puede hacer a cualquier hora, cualquier día, con cargo al saldo Flypass.
- [ ] Caso borde: si el saldo no alcanza, no se hace ningún cobro parcial; la app muestra cuánto falta y
      ofrece recargar.
- [ ] Caso borde: un período ya pagado no se puede volver a pagar.
- [ ] Después del pago, la app muestra la confirmación del pago.

Trazabilidad: insight 1 y línea base de taquilla en
[2026-12-10-1837](../../evidence/insights/2026-12-10-1837-entrevistas-mensualidades.md); propuesta de
valor de A1.

### Dejar el cobro automático, con aviso previo

Como Jorge Iván, quiero que la mensualidad se cobre sola cada mes con un aviso previo, para no tener que
acordarme ni estar presente el día del corte.

Criterios de aceptación:
- [ ] El cobro automático es opcional y viene apagado.
- [ ] Unos días antes de cada cobro llega un aviso con el monto, la fecha y la opción de no cobrar este mes.
- [ ] Se puede desactivar desde la app en cualquier momento antes del cobro.
- [ ] Caso borde: si el día del cobro el saldo no alcanza, no se cobra nada, se avisa de inmediato y el
      pago manual sigue disponible hasta el corte.
- [ ] Caso borde: si el período ya se pagó a mano, el cobro automático no se ejecuta.

Trazabilidad: insight 4 (los bloqueados piden tarjeta inscrita; 5 de 12 rechazan o condicionan el cobro
automático y piden aviso previo), `real`; T1: 7 de 15 registrados marcaron la casilla (descriptivo).

### Saber que mi cupo quedó al día

Como Jorge Iván, quiero ver en la app que mi mensualidad quedó al día, para entrar sin miedo a que me
bloqueen la talanquera.

Criterios de aceptación:
- [ ] Después del pago, la app muestra "al día hasta {fecha}".
- [ ] El estado de pago llega a The Parking el mismo día, en la conciliación diaria.
- [ ] Caso borde: si la conciliación del día falla, la app no muestra error al usuario; el equipo recibe
      una alerta y el estado se corrige antes de la siguiente apertura del parqueadero.

Trazabilidad: restricción del brief (conciliación diaria, estado el mismo día); insight 1 (bloqueo de
Tomás y Ricardo).

### Recibir la factura electrónica a mi nombre

Como Jorge Iván, quiero recibir a mi nombre la factura electrónica de la mensualidad y la de la comisión
apenas pago, para tener el soporte del pago sin perseguir a nadie.

Criterios de aceptación:
- [ ] Por cada pago, manual o automático, se emiten dos facturas electrónicas: la de la mensualidad y la
      de la comisión de $9.900.
- [ ] Las dos facturas salen a nombre del usuario, con el nombre y el documento que registró en el
      onboarding.
- [ ] Las dos llegan al correo del usuario en máximo 10 minutos después del pago y quedan disponibles en
      la app.
- [ ] Caso borde: si la emisión de una factura falla, el pago sigue válido y el cupo queda al día; la app
      avisa que la factura va en camino, y la factura se reemite y llega el mismo día.
- [ ] Caso borde: si el usuario no tiene correo verificado, la app se lo pide antes del primer pago.

Trazabilidad: propuesta de valor del producto ([overview](../../overview.md): facturas electrónicas de
ambos cobros en máximo 10 minutos); restricción del brief (facturación electrónica garantizada al
usuario); insight 3 en
[2026-12-10-1837](../../evidence/insights/2026-12-10-1837-entrevistas-mensualidades.md) (6 de 12
necesitan la factura y la reciben tarde o mal, `real`). Decisión de la PM del 2026-12-16: se garantiza
desde el MVP.

## Fuera de alcance en esta versión

- Cobro a tarjeta de crédito: solo saldo Flypass. No resuelve los atrasos por liquidez (3 de 7, `real`).
- Que otra persona pague por el mensualista (por ejemplo, una asistente).
- Pausar el cupo, paquetes de días o pago por quincena.
- Factura a nombre del NIT de la empresa. La factura a nombre del usuario sí entra (ver historias).
- Parqueaderos sin lista de espera, y otros integradores distintos de The Parking.
- Registro web en el computador.
- Ayuda del cajero en la taquilla (se observó en T1, no se probó).

## Hipótesis

Creemos que los mensualistas de parqueaderos con lista de espera que pagan en taquilla o por link y no
tienen Flypass se registrarán con medio de pago y pagarán su mensualidad desde la app, porque atrasarse
les cuesta un cupo que tardaron meses en conseguir y la taquilla tiene un horario que no es el suyo.

Nos equivocamos si menos del 15 % de los mensualistas que reciben la oferta se registra con medio de pago
antes del corte, o si menos del 40 % de los registrados paga su primera mensualidad por la app.

## Alternativas consideradas

Exploradas en: [solutions.md](../../opportunities/mensualidades-parqueadero/solutions.md)

- A2 `politica-operador-pago-flexible` — sin resultado: sigue en prueba (T3).
- A3 `recordatorio-corte` — sin resultado: sigue en prueba (T2).
- A4 `red-seguridad-talanquera` — sin resultado: sigue en prueba (T4).

## Probado antes de la spec

Probado en: [solution-tests.md](../../opportunities/mensualidades-parqueadero/solution-tests.md)

- T1 puerta falsa, todos los parqueaderos — `failed` (`real`, n=113: 13,3 %) · creencia 10. Decisión
  `change`; aplica a la versión anterior, no a esta.
- T6 puerta falsa, parqueaderos con lista de espera — `not run` · creencia 16 → riskiest belief
  `not tested (declared)`.
- T5 consulta técnica de alcance — `not run` · creencia 18 → `not tested (declared)`. Antes de correr,
  T5 se ajustó a esta spec el 2026-12-16: suma la pieza (e), la factura electrónica a nombre del
  usuario, y la tarjeta de crédito (c) queda como dato descriptivo.
- El precio queda cubierto por T6: el 2026-12-16, antes del envío, su página de oferta pasó a mostrar
  la comisión de $9.900, así que la misma señal prueba también la creencia 17. Sigue `not run`.

## Supuestos

Registrados en [overview.md](../../overview.md):

- [feature: pago-mensualidad-app] [value] En los parqueaderos de The Parking con lista de espera, al
  menos el 15 % de los mensualistas que pagan en taquilla o por link y no tienen Flypass se registra con
  medio de pago cuando se le ofrece pagar la mensualidad en la app… *(creencia 16, sin probar)*
- [opportunity: mensualidades-parqueadero] [viability] The Parking y los dueños de los parqueaderos
  aceptan recibir la mensualidad vía Flypass con conciliación diaria y estado de pago actualizado el
  mismo día. *(creencia 6)*
- [product] [viability] Una parte relevante de quienes pagan mensualidad de parqueadero pagaría a
  través de Flypass un plan mensual que incluya una comisión… *(creencia 2)*

Surgidos de esta spec (registrados el 2026-12-16):

- [feature: pago-mensualidad-app] [viability] Con la comisión de $9.900 por mensualidad visible en la
  oferta, al menos el 15 % de los mensualistas de parqueaderos con lista de espera que no tienen Flypass
  se registra con medio de pago. *(creencia 17; señal en contra `synthetic`)*
- [feature: pago-mensualidad-app] [feasibility] El pago manual y el cobro automático opcional con cargo
  al saldo Flypass, con conciliación diaria con The Parking y factura electrónica a nombre del usuario,
  se construyen en un mes y $30 M. *(creencia 18; reemplaza a la 11 para esta versión)*
- [feature: pago-mensualidad-app] [value] Al menos el 40 % de los mensualistas que se registran desde
  la oferta paga su primera mensualidad por la app, con cargo al saldo. *(creencia 19)*
- [feature: pago-mensualidad-app] [usability] Quienes activan el cobro automático y tienen saldo por
  recarga, no débito automático, tienen saldo suficiente el día del cobro en al menos 9 de cada 10
  cobros. *(creencia 20)*
