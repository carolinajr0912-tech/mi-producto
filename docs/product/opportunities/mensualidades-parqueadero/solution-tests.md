---
created: 2026-12-14 11:13
opportunity: mensualidades-parqueadero
solutions: docs/product/opportunities/mensualidades-parqueadero/solutions.md
status: analyzed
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

- **Test status:** analyzed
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
  desarrollo dentro de un mes y $30 M." (overview, creencia 11). Desde el 2026-12-16, antes de
  correr, prueba la versión de la [spec](../../features/pago-mensualidad-app/spec.md): "[feature:
  pago-mensualidad-app] [feasibility] El pago manual y el cobro automático opcional con cargo al saldo
  Flypass, con conciliación diaria con The Parking y factura electrónica a nombre del usuario, se
  construyen en un mes y $30 M." (overview, creencia 18). La 11 queda como dato descriptivo.
- **Risk:** [feasibility]
- **Test type:** technical-test
- **What we do:** tecnología de Flypass y de The Parking estiman por separado cinco piezas: (a) el
  pago manual de la mensualidad en la app, (b) el cobro automático opcional, (c) el cargo a tarjeta de
  crédito además del saldo, (d) la conciliación diaria con el estado actualizado el mismo día y (e) la
  factura electrónica a nombre del usuario, de la mensualidad y de la comisión, en máximo 10 minutos
  (agregada el 2026-12-16: la PM la exige desde el MVP). Cada pieza se estima en semanas calendario y
  en pesos, y se señalan sus dependencias.
- **With whom:** responsables técnicos de Flypass y de The Parking. **Owner: tech.**
- **Material needed:** una ficha de alcance de una página con las cinco piezas, las restricciones del
  brief (un mes, $30 M, un integrador, conciliación diaria, factura garantizada) y una tabla para la
  estimación por pieza.
  Queda fuera a propósito: el diseño de pantallas.
- **Material:** [materials/t5-pago-mensualidad-app/](materials/t5-pago-mensualidad-app/)
  — [ficha de alcance](materials/t5-pago-mensualidad-app/ficha-alcance.md) ·
  [hoja de captura y consolidado](materials/t5-pago-mensualidad-app/hoja-captura.md) ·
  [mensaje de solicitud](materials/t5-pago-mensualidad-app/mensaje-solicitud.md)
- **Duration:** una semana, la del 2026-12-15.
- **Signal and threshold:** estimación total de la versión de la spec, (a) + (b) + (d) + (e). Umbral:
  **≤ 4 semanas calendario y ≤ $30 M**, incluida la integración de The Parking. Dato descriptivo, sin
  umbral: si además cabe (c).
- **Decision rule:** continue si (a) + (b) + (d) + (e) caben · change si solo caben (a) + (d) + (e):
  A1 sale primero en manual y el cobro automático pasa a una fase siguiente; es otra versión y el dato
  de la casilla en T1 y T6 queda como descriptivo · discard si ni (a) + (d) + (e) caben. La factura (e)
  no se negocia.
- **Expected provenance:** real
- **Next step if it passes:** ready for spec, en cuanto T1 y su siguiente paso pasen.

## T6. pago-mensualidad-app: puerta falsa en parqueaderos con lista de espera

Segunda ronda de A1, la versión cambiada después de T1 (`change`). El resultado de T1 no aplica a esta
versión: cambian el segmento y el flujo desde el computador.

- **Test status:** ready
- **Designed:** 2026-12-16
- **Belief under test:** "[feature: pago-mensualidad-app] [value] En los parqueaderos de The Parking
  con lista de espera, al menos el 15 % de los mensualistas que pagan en taquilla o por link y no
  tienen Flypass se registra con medio de pago cuando se le ofrece pagar la mensualidad en la app, con
  una oferta que desde el computador lo pasa al celular." (overview, creencia 16). Desde el
  2026-12-16, con la comisión visible, la misma señal prueba también "[feature: pago-mensualidad-app]
  [viability] Con la comisión de $9.900 por mensualidad visible en la oferta, al menos el 15 %… se
  registra con medio de pago." (overview, creencia 17)
- **Risk:** [value] · [viability]
- **Test type:** fake-door
- **What we do:** el mismo mecanismo de T1. Unos 5 días antes del corte, The Parking envía por su canal
  habitual (correo o WhatsApp) la oferta de pagar la mensualidad desde la app Flypass. El link lleva a
  la página de oferta, con la casilla opcional de cobro automático, y luego al onboarding real. Al
  terminar, la pantalla de cierre honesta dice que el pago en la app arranca más adelante. Cambia en
  cuatro cosas:
  1. **Segmento:** solo parqueaderos de The Parking con lista de espera.
  2. **Computador:** si la página se abre en un computador, muestra un QR y ofrece enviar el link por
     WhatsApp o SMS para seguir en el celular. No hay registro web.
  3. **Sin ayuda en taquilla:** se le pide a The Parking que los cajeros no promuevan la oferta. Si
     pasa igual, esos registros se cuentan aparte y el resultado se lee con y sin ellos.
  4. **Precio visible:** la página de oferta muestra "Costo del servicio: $9.900 por mensualidad",
     antes del botón. Se agregó el 2026-12-16, antes del envío, para que la prueba cubra la oferta de la
     [spec](../../features/pago-mensualidad-app/spec.md). El mensaje no cambia.
- **With whom:** mensualistas de los parqueaderos de The Parking con lista de espera que pagan en
  taquilla o por link y no tienen cuenta Flypass. Quedan fuera Torre Caoba y Plaza Nogal, que ya
  recibieron la oferta en T1. Mínimo 100 mensajes entregados; si un corte no alcanza, se suma el
  siguiente con el mismo diseño. Con menos de 100, el resultado es `inconclusive`. Igual que en T1, la
  lista nunca sale de The Parking.
- **Material needed:** (1) el mensaje, el de T1 con el código del nuevo grupo; (2) la página de oferta
  de T1 más la detección del computador, el QR, el envío del link por WhatsApp o SMS y la comisión de
  $9.900; (3) la misma
  pantalla de cierre; (4) una hoja de captura con las columnas de T1 más `dispositivo` (computador o
  celular), `paso_al_celular` (sí o no), `cuenta_nueva` (sí o no, revisada para cada registro y no
  solo a mano) y `ayuda_taquilla` (sí o no). Antes de enviar, tecnología confirma que el onboarding
  guarda `origen`, `grupo`, `cobro_auto` y si la cuenta es nueva. Queda fuera a propósito: el pago real
  (no se cobra nada, tampoco la comisión), el registro web y cualquier mención del recordatorio (A3).
- **Material:** [materials/t6-pago-mensualidad-lista-espera/](materials/t6-pago-mensualidad-lista-espera/)
  — [mensaje](materials/t6-pago-mensualidad-lista-espera/mensaje.md) ·
  [página de oferta](materials/t6-pago-mensualidad-lista-espera/pagina-oferta.html) ·
  [pantalla de cierre](materials/t6-pago-mensualidad-lista-espera/pantalla-cierre.md) ·
  [instrucciones de envío](materials/t6-pago-mensualidad-lista-espera/instrucciones-envio.md) ·
  [hoja de captura](materials/t6-pago-mensualidad-lista-espera/hoja-captura.md). Antes de enviar,
  tecnología conecta el QR y el envío del link a servicios propios de Flypass y confirma que el
  onboarding guarda `desde` y `cuenta_nueva`.
- **Duration:** un ciclo de corte, o dos si el primero no llega a 100 entregados. Envío unos 5 días
  antes del corte, ventana abierta hasta el día del corte y una semana para consolidar.
- **Signal and threshold:** registros con medio de pago de cuentas nuevas, hechos antes del corte desde
  el link del grupo, ÷ mensajes entregados. Umbral: **≥ 15 %**, la misma vara de adquisición de T1,
  fijada antes de correr. Datos descriptivos, sin umbral: % de visitas desde el computador que pasan al
  celular y terminan; % de registros que marcan la casilla de cobro automático.
- **Decision rule:** continue si ≥ 15 % · change si está entre 5 % y menos de 15 % (por ejemplo,
  probar la ayuda en taquilla como versión nueva, con su propia prueba) · discard si < 5 %.
- **Expected provenance:** real
- **Next step if it passes:** Wizard of Oz: cobrar una mensualidad real por Flypass a unos 20 de los
  registrados, con conciliación manual con The Parking, para medir el pago y no solo el registro
  (creencia 19: al menos el 40 % de los registrados paga su primera mensualidad por la app).

## Resultados

### T1. pago-mensualidad-app: puerta falsa

- **Qué se observó:** 113 mensajes entregados al grupo A (126 enviados) en 4 parqueaderos. Envío el
  2026-12-23 (Alcázar salió el 2026-12-24, un día tarde) y corte el 2026-12-30; consolidación el
  2027-01-06. Hubo 35 visitantes de la página, 24 registros iniciados y 18 registros con medio de pago
  desde el link del grupo A. Datos: [resultados-data-capturada](materials/t1-pago-mensualidad-app/resultados-data-capturada.md).
- **Ajustes según el diseño (segmento y ventana):** no cuentan P07 (no es mensualista, le reenviaron el
  link), P21 (cuenta Flypass desde 2024) ni P16 (dejó el medio de pago el 2026-12-31, después del
  corte). Quedan **15 de 113 = 13,3 %**.
- **Desviaciones:** el 2026-12-24, el cajero de Torre Caoba mostró el mensaje en la taquilla y ayudó a
  P04, P05 y P06; no estaba en el diseño. Sin ellos, 12 de 113 = 10,6 %. Solo se verificó la cuenta
  existente de P21: si otros ya tenían Flypass, la tasa baja (saldría de `change` solo si 10 o más de
  los 15 la tenían). En P05 y P16 no quedó guardado el tipo de medio de pago.
- **Descriptivo, sin umbral:**
  - 7 de 15 (47 %) marcaron la casilla de cobro automático.
  - Con lista de espera (Torre Caoba, Plaza Nogal): 11 de 63 (17,5 %); sin la ayuda del cajero, 8 de
    63 (12,7 %). Sin lista de espera (Calle 72, Alcázar): 4 de 50 (8 %).
  - Fricción: 2 se frenaron en el computador porque la pantalla pedía bajar la app (P17, P31; a P31
    nadie le respondió antes del corte), 1 se fue en la verificación de identidad (P26) y 3 en el
    medio de pago (P11, P30, y P19 con tarjeta débito rechazada dos veces).
- **Procedencia:** `real`
- **Resultado:** `failed` (13,3 % < 15 %; las lecturas corregidas van de 10,6 % a 13,3 %).
- **Decisión:** `change`.

### T2, T3, T4, T5

`not run`. Siguen en `ready`.

## Decisión

**A1 `pago-mensualidad-app`: `change`.** 13,3 % no llega al 15 %, pero queda lejos del 5 % de descarte.
La versión nueva va solo a parqueaderos con lista de espera, con un flujo que funcione desde el
computador o pase al celular. Necesita su propia prueba: el resultado de T1 aplica a lo que se probó.
La ayuda en taquilla es otra variante que se observó, pero no se probó. A1 sigue pendiente de T5
(alcance técnico). La versión nueva se prueba en T6 (diseñada el 2026-12-16).

**A2, A3 y A4:** sin decisión; sus pruebas (T2, T3, T4) no han corrido.
