---
created: 2026-12-10 18:37
source: real
opportunity: mensualidades-parqueadero
interview_guide: docs/product/evidence/interview-guides/2026-12-08-1539-mensualidades-parqueadero.md
n: 12 entrevistas (modo exploración) · 10 en parqueadero comercial o de terceros · 2 institucionales (nómina, permiso semestral de cátedra)
sources:
  - notas/ensayo/entrevistas/2026-12-16-gustavo-restrepo.md — source: real
  - notas/ensayo/entrevistas/2026-12-16-juliana-echeverri.md — source: real
  - notas/ensayo/entrevistas/2026-12-17-laura-pineda.md — source: real
  - notas/ensayo/entrevistas/2026-12-17-tomas-villegas.md — source: real
  - notas/ensayo/entrevistas/2026-12-18-camilo-gaviria.md — source: real
  - notas/ensayo/entrevistas/2026-12-18-martha-cardona.md — source: real
  - notas/ensayo/entrevistas/2026-12-21-isabel-montoya.md — source: real
  - notas/ensayo/entrevistas/2026-12-21-jorge-munoz.md — source: real
  - notas/ensayo/entrevistas/2026-12-22-daniela-agudelo.md — source: real
  - notas/ensayo/entrevistas/2026-12-22-ricardo-londono.md — source: real
  - notas/ensayo/entrevistas/2026-12-23-adriana-bermudez.md — source: real
  - notas/ensayo/entrevistas/2026-12-23-mauricio-correa.md — source: real
---

# Insights: entrevistas a mensualistas de parqueadero

> **Evidencia real.** 12 entrevistas reales de exploración, confirmadas como reales por la responsable
> de producto el 2026-12-10. Reemplaza el análisis `2026-12-09-1945-entrevistas-ensayo-v2-mensualidades.md`,
> que las había tratado por error como sintéticas (el commit `cc0d7d1` las describía así). Las fechas de
> los encabezados (16 a 23 de diciembre) son posteriores al día de este análisis: conviene revisarlas.
> Las comparaciones con el "primer set" se refieren a entrevistas de ensayo sintéticas, ya retiradas
> del repositorio; solo indican recurrencia y no suman evidencia.

## Mapa rápido del corpus

| Cómo paga | Personas | Pagó tarde en 12 meses | Consecuencia más grave |
|---|---|---|---|
| Link por email (tarjeta) | Juliana, Tomás | 1/2 | Bloqueo en talanquera + recargo $20k (Tomás) |
| Transferencia + comprobante (correo o WhatsApp) | Laura, Isabel, Mauricio | 3/3 | Pérdida del cupo, 4 meses de lista (Mauricio) · recargo $15k (Laura) · pago doble (Isabel) |
| Transferencia programada en su banco | Adriana | 0/1 | Ninguna |
| Taquilla (efectivo o datáfono) | Gustavo, Camilo, Ricardo | 2/3 | Bloqueo + recargo $25k + amenaza de perder el cupo (Ricardo) |
| QR de Nequi en la caseta (moto) | Daniela | 1/1 (dos veces) | Ninguna |
| Nómina / permiso semestral de cátedra | Martha, Jorge | — | Sus dolores son otros |

Causa del último pago tardío en el segmento comercial (n=7): **liquidez o ingresos que llegan después del
corte** 3 (Laura, Ricardo, Mauricio) · **olvido con la plata disponible** 2 (Tomás, Daniela) · decide
pagar cuando usa el cupo 1 (Camilo) · cambio de cuenta del operador avisado por email 1 (Isabel).

## 1. El riesgo de perder el cupo solo duele donde hubo lista de espera, y ahí sí se materializa

Los cuatro mensualistas comerciales que esperaron tres meses o más por el cupo (Laura 3, Tomás 3, Mauricio 4,
Ricardo 6) pagaron tarde en el último año y sufrieron una consecuencia: recargo, bloqueo en la talanquera,
amenaza de perder el cupo "a la segunda vez" o la pérdida efectiva del cupo (Mauricio, durante una
incapacidad). Los cuatro expresan miedo a volver a la lista. En cambio, ninguno de los cuatro que no
esperaron (Gustavo, Camilo, Isabel, Daniela) teme perder el cupo, aunque tres de ellos también pagan tarde:
allí el portero avisa y perdona el recargo. El costo de volver a la lista es alto: entre $12k y $13k diarios
por horas, casi $300k al mes en el caso de Mauricio, más de lo que pagaba de mensualidad. Implica que el
segmento con dolor no es "mensualista" en general sino **mensualista en un parqueadero con lista de espera**,
y que The Parking puede identificar esos parqueaderos para empezar el MVP por ahí.

> Evidence: "Me dio un poquito de miedo, la verdad, porque ese cupo me costó tres meses conseguirlo." —
> Laura Pineda
>
> "¿Quién me va a quitar el puesto? Hay como cincuenta puestos vacíos de motos." — Daniela Agudelo ·
> también Tomás Villegas (30 días sin pago y se libera el cupo), Ricardo Londoño (una colega perdió el cupo
> por dos atrasos), Mauricio Correa (perdió el cupo)

**Recurrencia:** 4/4 con lista ≥ 3 meses tuvieron consecuencia y temor · 0/4 sin lista temen perder el cupo.

## 2. Tanto como el olvido, atrasa la liquidez: la tarjeta de crédito es el amortiguador que ya usan

En tres de los siete atrasos la causa fue que la plata no estaba el día del corte: Laura cobra el 15 y el 30
y el parqueadero exige pagar antes del 5; a Ricardo le llegaron tarde las comisiones; Mauricio es
independiente y dejó de pagar en dos meses flojos. Los tres rechazan o recelan del débito automático porque
"me puede rebotar" (a Laura un débito fallido ya le costó $40k de mora). Su arreglo fue pagar con tarjeta
de crédito: Ricardo paga $32k al mes de cuota de manejo justamente para tener ese colchón y no volver a
atrasarse, y Juliana pagó un 2 % de comisión en el predial "por el respiro de caja". Implica que, para
este grupo, un plan que debite de un **saldo prepagado** (como hoy exige Flypass) no resuelve el problema;
lo que encaja es cobrar a tarjeta de crédito, escoger la fecha de cobro y, quizá, partir el pago por
quincena. Es una tensión directa con una restricción del producto actual.

> Evidence: "Ahora la pago con la tarjeta de crédito el primer día hábil, tenga o no tenga en la cuenta.
> [...] Treinta y dos mil al mes por no estar pendiente de la quincena para varias cosas, me parece bien." —
> Ricardo Londoño
>
> "Si se paga el primero y yo no tengo plata, ¿qué pasa? Me rebota." — Laura Pineda · también Mauricio
> Correa ("no me gusta que me saquen plata de la cuenta un día que yo no tengo")

**Recurrencia:** 3/7 atrasos por liquidez · 3/12 pagan con tarjeta de crédito para no depender de la
quincena.

## 3. La factura a nombre de la empresa, a tiempo, es el dolor de quienes nunca pagan tarde

Seis de los doce necesitan la factura electrónica para que les reembolsen o para deducirla (Juliana, Camilo,
Adriana, Gustavo, Isabel, Mauricio), y la factura llega días después del pago, a nombre equivocado o nunca.
Cuatro reportan una pérdida o un costo concreto: Juliana perdió $160k de reembolso porque la factura salió
a su nombre y no al NIT de la firma; Adriana adelanta $840k y su asistente tiene una plantilla de correo
para reclamar facturas cada mes; a Camilo le rechazaron $300k en parqueaderos porque la factura llegó
después del cierre de Concur; a Mauricio le faltan dos o tres facturas al año para declarar renta. Adriana
y Juliana tienen el pago resuelto y lo dicen explícitamente: lo que cambiarían es la factura. Implica que
la factura con NIT, registrada una vez y entregada en minutos (Flypass ya envía la factura en ≤ 10 min),
puede atraer a un perfil que el problema del olvido no alcanza.

> Evidence: "Que el pago está resuelto. Lo que no está resuelto es la factura. Si la factura llegara el
> mismo día del pago, no tendría ningún problema con ese parqueadero." — Adriana Bermúdez
>
> "Eso de estar persiguiendo una factura es lo que más rabia me da. No el pago, el pago es nada." —
> Juliana Echeverri · también Camilo Gaviria, Mauricio Correa, Isabel Montoya, Gustavo Restrepo

**Recurrencia:** 6/12 necesitan la factura · 4/12 con pérdida o costo concreto. **Aparece también en el
primer set de ensayo, sintético (5/12).**

## 4. Los bloqueados piden dejar la tarjeta inscrita y el operador se la niega; otros cinco quieren control

Tomás y Ricardo, los dos bloqueados en la talanquera, pidieron después dejar la tarjeta inscrita para que el
cobro saliera solo, y The Parking les dijo que su sistema no lo permite. Tomás tiene todo lo demás
automatizado ("lo único manual es el parqueadero") y ya paga por comodidad (Flypass en peajes, abordaje
prioritario). Adriana lo resolvió por su cuenta con una transferencia programada. En el otro extremo, cinco
rechazan o condicionan el cobro automático por razones concretas: un débito duplicado que tardó cuatro
meses en devolverse (Gustavo), el miedo a un rebote (Laura), no querer pagar un mes que no usa (Camilo), una
contadora que aprueba cada pago antes de que salga (Isabel) e ingresos variables (Mauricio). Implica que los
adoptantes tempranos son asalariados con ingresos estables que ya automatizan sus pagos y sufrieron un
bloqueo, y que para el resto el cobro necesita aviso previo, fecha elegible y aprobación o pausa desde la
app.

> Evidence: "Que no tiene sentido que en el 2026 un parqueadero de un edificio corporativo me haga pagar con
> link cada mes. Todo lo demás de mi vida se paga solo." — Tomás Villegas
>
> "Y si eso es para venderme algo automático, ya sabes la respuesta." — Gustavo Restrepo · también Ricardo
> Londoño (pidió tarjeta inscrita, le dijeron que no), Camilo Gaviria, Isabel Montoya, Mauricio Correa

**Recurrencia:** 2/12 pidieron tarjeta inscrita y se la negaron · 1/12 automatizó por su cuenta · 5/12
rechazan o condicionan el cobro automático. **El primer set de ensayo, sintético, mostró lo mismo (7/12 con condiciones).**

## 5. La mensualidad fija de 30 días no le sirve a casi la mitad: piden congelar, días, quincenas o semestre

Cinco mensualistas describen, sin que se les pregunte, otro formato: Mauricio pagaría la mitad para
congelar el cupo durante una incapacidad (no poder hacerlo le costó el cupo); Camilo, que va dos o tres días
a la semana y vio subir la tarifa un 12 %, quiere un plan de diez días y piensa cancelar; Laura quiere
partirla por quincena; Gustavo paga el semestre por el 5 % de descuento; y Martha pide cupos nocturnos para
las auxiliares, que hoy parquean en la calle porque el cupo es "mensual y no por horario". Implica que un
plan Flypass que solo replique la mensualidad actual compite en comodidad, mientras que la pausa, los
paquetes de días o el cobro fraccionado son diferenciadores que el operador hoy no ofrece. Pero cada formato
cambia la economía del parqueadero, así que depende de The Parking y de los dueños.

> Evidence: "Que debería existir una forma de congelar el cupo. Por enfermedad, por vacaciones largas, lo que
> sea. Pagar una parte y que le guarden a uno el puesto. Yo hubiera pagado la mitad con gusto." — Mauricio
> Correa
>
> "Yo necesitaría pagar por los días que voy, un plan de diez días al mes, algo así. Eso no existe." —
> Camilo Gaviria · también Laura Pineda, Gustavo Restrepo, Martha Cardona

**Recurrencia:** 5/12 piden un formato distinto. **En el primer set de ensayo, sintético, 3/12 pidieron pausar o cambiar de
formato.**

## Señales menores

- **El aviso lo da una persona, después del corte y con tolerancia:** Wilson (Gustavo), don Óscar (Daniela),
  el muchacho de la talanquera (Camilo), el vigilante (Isabel). Nadie con ese aviso humano fue bloqueado.
  El email no funciona como aviso: a Tomás le llega entre promociones; Isabel no vio el cambio de cuenta.
  Ricardo pide "un mensaje el cuatro: Ricardo, mañana vence" e Isabel pide WhatsApp. **Recurrente con el
  primer set.**
- **El operador también falla:** cambio de cuenta bancaria mal avisado (Isabel pagó doble y perdió cuatro
  horas), sobreventa sin cupo asignado (Juliana pagó $32k por horas), correos sin acuse de recibo (Laura).
- **Institucional sin dolor de pago:** Martha (nómina) "ni piensa en eso"; Jorge (cátedra) depende del
  contrato firmado y hace 40 minutos de fila cada semestre. Coincide con el primer set de ensayo y con la
  investigación secundaria.

## Preguntas para la siguiente ronda

- ¿Qué proporción de los parqueaderos de The Parking tiene lista de espera, y cuántos mensualistas hay en
  ellos?
- Entre quienes pagan tarde, ¿cuánto pesa el olvido y cuánto la liquidez? ¿Aceptarían un plan que cobre a
  tarjeta de crédito en lugar de un saldo prepagado?
- ¿La factura con NIT a tiempo bastaría por sí sola para que alguien se registre en Flypass?
- ¿The Parking y los dueños aceptarían pausar el cupo o vender paquetes de días a través de Flypass?
