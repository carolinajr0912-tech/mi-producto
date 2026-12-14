---
created: 2026-12-14 11:13
opportunity: mensualidades-parqueadero
solutions: docs/product/opportunities/mensualidades-parqueadero/solutions.md
status: ready
---

# Pruebas de solución para: Mensualistas que se atrasan en el pago y arriesgan su cupo

## Por qué probar

Las cuatro alternativas van a testeo (A1 pago en la app, A2 política del operador, A3 recordatorio,
A4 red en la talanquera). Las 12 entrevistas reales prueban el dolor, pero nadie ha reaccionado
todavía a ninguna de estas soluciones. No sabemos si un mensualista sin Flypass se registra para pagar
o para recibir un aviso (A1, A3). Tampoco sabemos si The Parking y los dueños adoptarían una política
que no los obliga (A2) o renunciarían al bloqueo como herramienta de cobro (A4). Ni si A1 cabe en un
mes y $30 M.

**Orden sugerido.** T3, T4 y T5 primero, en la semana del 2026-12-15: son conversaciones y una
consulta, y deciden si A2 y A4 siguen en pie. En esas mismas reuniones se le pide a The Parking que
envíe el mensaje de T1 y T2 en el próximo corte.

## T1. pago-mensualidad-app: puerta falsa "paga tu mensualidad en la app"

- **Test status:** ready
- **Designed:** 2026-12-14
- **Belief under test:** "[feature: pago-mensualidad-app] [value] Al menos el 15 % de los mensualistas
  de The Parking que pagan en taquilla o por link y no tienen Flypass se registra y paga una
  mensualidad por la app cuando se le ofrece." (overview, creencia 10)
- **Risk:** [value]
- **Test type:** fake-door
- **What we do:** unos 5 días antes del corte, The Parking envía por su canal habitual (correo o
  WhatsApp) un mensaje al grupo A con la oferta de pagar la mensualidad desde la app Flypass. El link
  lleva a una página con la oferta y una casilla opcional, "quiero que se cobre solo cada mes, con
  aviso previo". Luego sigue el onboarding real de Flypass: registro y medio de pago. Al terminar, una
  pantalla honesta dice que el pago de la mensualidad en la app arranca más adelante, que se le
  avisará y que este mes pague como siempre. Por eso esta prueba mide el registro con medio de pago,
  no el pago: el pago es el siguiente paso.
- **With whom:** mensualistas de The Parking que pagan en taquilla o por link y no tienen cuenta
  Flypass. The Parking los asigna al azar a los grupos A (T1) y B (T2). Mínimo 100 mensajes
  entregados por grupo; con menos, el resultado es `inconclusive`. La lista nunca sale de The Parking:
  Flypass solo ve los registros que llegan por el link de cada grupo.
- **Material needed:** (1) el texto del mensaje del grupo A, sin mencionar el recordatorio; (2) la
  página de oferta con la casilla de cobro automático y el link al onboarding real, marcado con el
  código del grupo; (3) la pantalla de cierre honesta; (4) una hoja de captura por grupo: enviados,
  entregados, clics, registros iniciados, registros con medio de pago, casillas de cobro automático
  marcadas. Queda fuera a propósito: el pago real, la comisión y el precio (la comisión es la
  creencia 2, otra prueba) y cualquier mención de A3.
- **Material:** [materials/t1-pago-mensualidad-app/](materials/t1-pago-mensualidad-app/)
  — [mensaje del grupo A](materials/t1-pago-mensualidad-app/mensaje-grupo-a.md) ·
  [página de oferta](materials/t1-pago-mensualidad-app/pagina-oferta.html) ·
  [pantalla de cierre](materials/t1-pago-mensualidad-app/pantalla-cierre.md) ·
  [instrucciones de envío, T1 y T2](materials/t1-pago-mensualidad-app/instrucciones-envio.md) ·
  [hoja de captura](materials/t1-pago-mensualidad-app/hoja-captura.md). Antes de enviar, tecnología
  confirma que el onboarding guarda `origen`, `grupo` y `cobro_auto` y muestra la pantalla de cierre.
- **Duration:** un ciclo de corte: envío unos 5 días antes del corte, ventana abierta hasta el día del
  corte, y una semana para consolidar.
- **Signal and threshold:** registros con medio de pago desde el link del grupo A ÷ mensajes
  entregados al grupo A. Umbral: **≥ 15 %**. Dato descriptivo, sin umbral: % de esos registros que
  marcaron la casilla de cobro automático.
- **Decision rule:** continue si ≥ 15 % · change si está entre 5 % y menos de 15 % (probar otro
  canal o mensaje, o solo parqueaderos con lista de espera, como versión nueva con su propia prueba) ·
  discard si < 5 %.
- **Expected provenance:** real
- **Next step if it passes:** Wizard of Oz: cobrar una mensualidad real por Flypass a unos 20 de los
  registrados, con conciliación manual con The Parking, para medir el pago y no solo el registro.

## T2. recordatorio-corte: puerta falsa "recibe un recordatorio antes del corte"

- **Test status:** ready
- **Designed:** 2026-12-14
- **Belief under test:** "[feature: recordatorio-corte] [value] Los mensualistas sin Flypass se
  registran en Flypass para recibir un recordatorio del corte." (overview, creencia 13)
- **Risk:** [value]
- **Test type:** fake-door
- **What we do:** el mismo envío que T1, al grupo B, con otra oferta: recibir por push o WhatsApp un
  aviso unos días antes del corte, registrándose en Flypass. El link lleva a una página con la oferta
  y luego al onboarding real. La pantalla de cierre dice que los recordatorios arrancan más adelante.
- **With whom:** el grupo B del sorteo de T1, con el mismo segmento y el mismo mínimo de 100 mensajes
  entregados.
- **Material needed:** (1) el texto del mensaje del grupo B, sin mencionar el pago en la app; (2) la
  página de oferta con el link al onboarding, marcado con el código del grupo; (3) la pantalla de
  cierre; (4) la misma hoja de captura que T1, sin la casilla de cobro automático. Queda fuera a
  propósito: cualquier pago y cualquier mención de A1.
- **Material:** [materials/t2-recordatorio-corte/](materials/t2-recordatorio-corte/)
  — [mensaje del grupo B](materials/t2-recordatorio-corte/mensaje-grupo-b.md) ·
  [página de oferta](materials/t2-recordatorio-corte/pagina-oferta.html) ·
  [pantalla de cierre](materials/t2-recordatorio-corte/pantalla-cierre.md) ·
  [hoja de captura](materials/t2-recordatorio-corte/hoja-captura.md). El envío sigue las
  [instrucciones de T1](materials/t1-pago-mensualidad-app/instrucciones-envio.md).
- **Duration:** igual que T1, en el mismo ciclo.
- **Signal and threshold:** registros con medio de pago desde el link del grupo B ÷ mensajes
  entregados al grupo B. Umbral: **≥ 15 %**, la misma vara que A1, porque el resultado buscado es el
  mismo: adquisición.
- **Decision rule:** continue si ≥ 15 % · change si está entre 5 % y menos de 15 % · discard si
  < 5 %. Si T1 y T2 pasan y T2 queda a 3 puntos o menos de T1, A3 sigue como la versión mínima de
  A1.
- **Expected provenance:** real
- **Next step if it passes:** concierge: enviar a mano el recordatorio del siguiente corte a los
  registrados y medir el pago a tiempo frente al ciclo anterior.

## T3. politica-operador-pago-flexible: conversación con The Parking y los dueños

- **Test status:** ready
- **Designed:** 2026-12-14
- **Belief under test:** "[feature: politica-operador-pago-flexible] [viability] The Parking y al menos
  un dueño de su cartera aceptan aplicar, en al menos un parqueadero, el pago fuera de taquilla y días
  de gracia antes del recargo o el bloqueo." (overview, creencia 15)
- **Risk:** [viability]
- **Test type:** buyer-conversation
- **What we do:** reunión de 45 minutos con quien decide en The Parking y por separado con 3 dueños de
  su cartera. Se presenta una propuesta concreta: pago por transferencia o QR fuera del horario con
  confirmación el mismo día, aviso por WhatsApp 3 días antes del corte y 5 días de gracia antes del
  recargo o el bloqueo. Al final se pide un compromiso: aplicarla en un parqueadero durante el próximo
  ciclo, con fecha.
- **With whom:** quien decide en The Parking (gerencia u operaciones) y 3 dueños de su cartera, al
  menos uno con lista de espera. A los dueños los contacta Flypass, en su propio nombre: The Parking
  es el aliado tecnológico y no aparece ante ellos. La reunión con The Parking se agenda directamente.
- **Material needed:** (1) un guion corto con la propuesta concreta y la pregunta de compromiso al
  final; (2) una hoja de una página con la propuesta para dejarles; (3) una hoja de captura por
  persona: acepta, acepta con condiciones (cuáles) o rechaza (por qué), y el compromiso con fecha y
  parqueadero. Queda fuera a propósito: Flypass como canal de pago, para que la respuesta sea sobre la
  política y no sobre Flypass.
- **Material:** [materials/t3-politica-operador-pago-flexible/](materials/t3-politica-operador-pago-flexible/)
  — [guion](materials/t3-politica-operador-pago-flexible/guion.md) ·
  [hoja de propuesta](materials/t3-politica-operador-pago-flexible/hoja-propuesta.md) ·
  [hoja de captura](materials/t3-politica-operador-pago-flexible/hoja-captura.md) ·
  [mensaje de convocatoria](materials/t3-politica-operador-pago-flexible/mensaje-convocatoria.md)
- **Duration:** una semana, la del 2026-12-15.
- **Signal and threshold:** compromiso con fecha, no "nos parece bien". Umbral: **The Parking y al
  menos 1 de 3 dueños se comprometen** a aplicarla en al menos un parqueadero durante el próximo
  ciclo.
- **Decision rule:** continue si se alcanza el umbral · change si aceptan solo con condiciones que
  cambian el mecanismo (por ejemplo, pago fuera de taquilla sin días de gracia); esa versión necesita
  su propia prueba · discard si The Parking o los 3 dueños rechazan.
- **Expected provenance:** real
- **Next step if it passes:** piloto de un ciclo en el parqueadero comprometido, que mide la creencia
  12 ("los atrasos con recargo o bloqueo no caen de forma visible frente a hoy") contra el ciclo
  anterior.

## T4. red-seguridad-talanquera: conversación con The Parking y los dueños

- **Test status:** ready
- **Designed:** 2026-12-14
- **Belief under test:** "[feature: red-seguridad-talanquera] [viability] Los dueños de los
  parqueaderos de The Parking aceptan no bloquear al mensualista vencido y cobrarle por uso vía
  Flypass." (overview, creencia 14)
- **Risk:** [viability]
- **Test type:** buyer-conversation
- **What we do:** en la misma reunión que T3, pero como bloque aparte y con su propia pregunta de
  compromiso. Se presenta una propuesta concreta: si la mensualidad está vencida, la placa o el tag no
  se bloquea; cada uso se cobra a la tarifa por horas a la cuenta Flypass, durante un máximo de 15
  días o hasta ponerse al día. Al final se pide aceptar probarla en un parqueadero.
- **With whom:** los mismos 3 dueños de T3, al menos uno con lista de espera, y quien decide en The
  Parking.
- **Material needed:** (1) un bloque del guion con la propuesta concreta, un ejemplo en pesos para un
  mensualista vencido 5 días y la pregunta de compromiso; (2) una hoja de captura por dueño: acepta,
  acepta con condiciones (cuáles) o rechaza (por qué), y si su parqueadero tiene lista de espera.
  Queda fuera a propósito: el prorrateo de la mensualidad, para no abrir dos mecanismos.
- **Material:** [materials/t4-red-seguridad-talanquera/](materials/t4-red-seguridad-talanquera/)
  — [bloque del guion](materials/t4-red-seguridad-talanquera/bloque-guion.md) ·
  [hoja de captura](materials/t4-red-seguridad-talanquera/hoja-captura.md). La convocatoria es la
  [de T3](materials/t3-politica-operador-pago-flexible/mensaje-convocatoria.md): misma reunión.
- **Duration:** la misma semana que T3.
- **Signal and threshold:** aceptación explícita de probarla en un parqueadero. Umbral: **al menos 2
  de 3 dueños aceptan**, y al menos uno de ellos tiene lista de espera.
- **Decision rule:** continue si se alcanza el umbral · change si aceptan solo con una condición que
  cambia el mecanismo (por ejemplo, cobrar también el recargo, o solo 3 días); esa versión necesita su
  propia prueba · discard si 0 o 1 dueño acepta, o si ninguno de los que aceptan tiene lista de
  espera.
- **Expected provenance:** real
- **Next step if it passes:** consulta técnica sobre si The Parking puede reconocer al mensualista
  vencido en la talanquera y cobrarle por uso vía Flypass; luego, piloto en el parqueadero con lista
  de espera.

## T5. pago-mensualidad-app: consulta técnica de alcance

- **Test status:** ready
- **Designed:** 2026-12-14
- **Belief under test:** "[feature: pago-mensualidad-app] [feasibility] El pago manual y el cobro
  automático opcional, con cargo a tarjeta de crédito además del saldo, se construyen como un solo
  desarrollo dentro de un mes y $30 M." (overview, creencia 11)
- **Risk:** [feasibility]
- **Test type:** technical-test
- **What we do:** tecnología de Flypass y de The Parking estiman por separado cuatro piezas: (a) el
  pago manual de la mensualidad en la app, (b) el cobro automático opcional, (c) el cargo a tarjeta de
  crédito además del saldo y (d) la conciliación diaria con el estado actualizado el mismo día. Cada
  pieza se estima en semanas calendario y en pesos, y se señalan sus dependencias.
- **With whom:** responsables técnicos de Flypass y de The Parking. **Owner: tech.**
- **Material needed:** una ficha de alcance de una página con las cuatro piezas, las restricciones del
  brief (un mes, $30 M, un integrador, conciliación diaria) y una tabla para la estimación por pieza.
  Queda fuera a propósito: el diseño de pantallas.
- **Material:** [materials/t5-pago-mensualidad-app/](materials/t5-pago-mensualidad-app/)
  — [ficha de alcance](materials/t5-pago-mensualidad-app/ficha-alcance.md) ·
  [hoja de captura y consolidado](materials/t5-pago-mensualidad-app/hoja-captura.md) ·
  [mensaje de solicitud](materials/t5-pago-mensualidad-app/mensaje-solicitud.md)
- **Duration:** una semana, la del 2026-12-15.
- **Signal and threshold:** estimación total de (a) + (b) + (c) + (d). Umbral: **≤ 4 semanas
  calendario y ≤ $30 M**, incluida la integración de The Parking.
- **Decision rule:** continue si las cuatro piezas caben · change si solo caben (a) + (d): A1 sale
  primero en manual y el cobro automático pasa a una fase siguiente; es otra versión y el dato de la
  casilla en T1 queda como descriptivo · discard si ni (a) + (d) caben.
- **Expected provenance:** real
- **Next step if it passes:** ready for spec, en cuanto T1 y su siguiente paso pasen.

## Resultados

*(Lo agrega /analyze-solution-tests.)*

## Decisión

*(Lo agrega /analyze-solution-tests.)*
