---
created: 2026-12-09 19:23
source: survey
data: synthetic
opportunity: mensualidades-parqueadero
survey_design: docs/product/evidence/surveys/2026-12-08-1527-mensualidades-parqueadero.md
results: docs/product/evidence/surveys/respuestas_encuesta.csv
n: 40 respuestas · 36 calificadas (34 completas + 2 parciales)
compares_with: docs/product/evidence/insights/2026-12-09-1832-mensualidades-parqueadero.md
---

# Análisis de encuesta v2: cómo pagan hoy los mensualistas de parqueadero

> **Datos sintéticos.** Todas las filas del export tienen `procedencia = synthetic` (y fechas hasta el
> 2026-12-18, posteriores a la fecha del análisis). Este documento es práctica de análisis: **no es
> evidencia real** y no se usa para confirmar, contradecir ni debilitar creencias del overview.

## Denominador y límites

- **40 respuestas** sobre una base de ~1.000 mensualistas de The Parking → **4 % de respuesta** (debajo del
  5–15 % esperado). La tasa por canal no se puede calcular: se desconoce el reparto de la base entre email
  y WhatsApp.
- Canal: Email 26 · WhatsApp 14. Descalificadas 4 (todas por email): 1 no paga mensualidad, 2 la paga la
  empresa, 1 la paga otra persona. Parciales 2 (ambas por email).
- **Calificadas: 36** — institucional 19, comercial o de terceros 11, cerca de casa 5, otro 1.
  **Ningún segmento llegó a la meta de 30 → todo el análisis es direccional.**
- **Canal y segmento están confundidos:** el email trajo 16 de los 19 institucionales; WhatsApp trajo 8 de
  los 11 comerciales. Pagaron tarde 7/14 por WhatsApp vs. 6/22 por email, pero dentro de cada segmento la
  brecha se reduce (comercial: WhatsApp 7/8, email 2/3; institucional: email 3/16, WhatsApp 0/3): la
  diferencia de canal es sobre todo diferencia de segmento.
- Un solo canal (The Parking): la frecuencia de pago tardío es un **piso**; los resultados no representan
  a mensualistas fuera de The Parking.
- **Calidad de datos:** R023 marca "Flypass" y "Ninguno" en Q10 · R037 dice nómina en S2 pero pagó en
  efectivo en taquilla (Q2) · R016 trabaja en el sector (R1 = Sí).

## O1 — Cómo pagan hoy y en qué tipo de parqueadero

| Q2 medio de pago | Institucional (19) | Comercial (11) | Casa (5) | Otro (1) | Total (36) |
|---|---|---|---|---|---|
| Descuento de nómina | 15 | 0 | 0 | 0 | 15 |
| Efectivo en taquilla | 2 | 6 | 0 | 0 | 8 |
| Tarjeta en taquilla | 1 | 3 | 0 | 1 | 5 |
| Transferencia/PSE/Nequi/Daviplata | 1 | 2 | 4 | 0 | 7 |
| Débito automático programado | 0 | 0 | 1 | 0 | 1 |

- Q3 monto: < $150k 4 · $150–250k 18 · $250–350k 10 · > $350k 3 · prefiere no decir 1. El comercial paga
  más (9/11 sobre $250k) que el institucional (14/19 entre $150–250k).
- Q11 relación laboral (n=34): empleado de nómina 19 · independiente 7 · contratista 6 · otra 2.
- Subgrupo nuevo: **institucionales sin nómina** (S2 = "La pago yo"): 3/19 (R011, R017, R030); 2 de ellos
  pagaron tarde.
- **Se creía:** el dolor era parecido en ambos segmentos. **Los datos muestran:** dos mundos — el
  institucional paga por nómina (15/19); el comercial paga en taquilla (9/11).
- **Decisión:** enfocar la oportunidad en quien paga en taquilla sin nómina, más que en el tipo de
  parqueadero.

## O2 — Pago tardío y temor a perder el cupo

| | Institucional | Comercial | Casa |
|---|---|---|---|
| Pagó tarde ≥ 1 vez en 12 meses (Q4) | 3/19 | 9/11 (82 %) | 0/5 |
| Q7 preocupación ≥ "A veces" | 0/17 | 8/10 | 0/5 |

- Total Q4 (n=36): se cobra sola 15 · ninguna 8 · 1 vez 7 · 2–3 veces 5 · 4 o más 1 → 13/36 pagaron tarde.
- **Corte por medio de pago:** pagaron tarde **10/14 de quienes pagan en taquilla** (efectivo o tarjeta)
  vs. 3/22 del resto (nómina 1/15, transferencia 2/7, débito 0/1).
- Por relación laboral: contratistas 5/6 · independientes 4/7 · empleados de nómina 3/19.
- Los 3 atrasos institucionales son atípicos: R011 (paga por transferencia, olvido), R017 (contratista,
  tesorería de 8 a 12), R038 (cambio de nómina).
- **Q5 razón del último pago tardío (n=13):** **no pudo ir a pagar (horario, viaje) 8 (62 %)** · se le
  olvidó 2 · sin fondos 1 · error del parqueadero o del medio de pago 1 · error de nómina 1.
  En el comercial (n=9): no pudo ir 6 · olvido 1 · fondos 1 · error 1.
- **Q6 consecuencia (n=13, múltiple):** nada 6 · **recargo 5 (todos comerciales)** · bloqueo de acceso 1 ·
  pérdida del cupo 1 · compromiso de pago firmado 1 · correo de cartera 1.
- Q7 total (n=33): nunca 17 · rara vez 8 · a veces 5 · con frecuencia 2 · siempre 1.
- **Se creía:** el riesgo nace del **olvido**. **Los datos muestran:** el dolor existe en el comercial,
  con recargo como consecuencia más común, pero su causa es **que el pago presencial está atado al horario
  de la taquilla**; el olvido es marginal (2/13).
- **Decisión:** seguir con la oportunidad, replanteada como "pagar a tiempo fuera del horario de la
  taquilla", antes de `/explore-solutions`.

## O3 — Cobros por comodidad y disposición a pagar

- **Q8 (n=35):** ninguno 23 · comisión PSE 7 · recarga de tag 6 · membresía app 2 · costo de débito
  automático 1 → 12/35 ya pagan algún cobro por comodidad (comercial 5/10 · institucional 3/19 · casa 3/5).
- **Q9 (n=31):** débito Flypass de $9.900 **5 (16 %)** · seguir igual 26. Comercial 2/9 · institucional
  2/16 · casa 0/5 · otro 1/1.
- Anclaje con Q8 y Q10: **los 5 que eligen el débito ya son usuarios Flypass y ya pagan la recarga del
  tag.**
- Entre quienes pagaron tarde, 3/11 eligen el débito — y los 3 ya son usuarios Flypass. **Entre quienes
  pagaron tarde y no tienen tag: 0/7.**
- $9.900 ≈ 3–4 % de una mensualidad comercial típica ($250–350k).
- **Decisión:** a este precio y formato, la comisión solo convence a usuarios actuales de Flypass; no
  sirve para traer usuarios nuevos.

## O4 — ¿Usuarios nuevos para Flypass?

- Q10 (n=34): Flypass 12 · Gopass 4 · Facilpass 1 · ninguno 18 (R023 marca Flypass y Ninguno).
- Usuarios Flypass: institucional 8/18 · comercial 3/10 · casa 0/5.
- **Entre quienes pagaron tarde, 7/13 no tienen ningún tag** → hay potencial de usuarios nuevos, pero hoy
  rechazan el cobro (ver O3).

## Respuestas abiertas (Q12, 21 con contenido)

| Tema | Menciones | Verbatim |
|---|---|---|
| Ir a la taquilla en su horario (presencial, solo efectivo/datáfono) | 6 | R032: "la administracion cierra a las 4, por eso se me pasa la fecha" · R040: "no hay forma de pagar por fuera del horario, ni transferencia" |
| Sin incomodidad | 6 | R033: "pago en efectivo el primer dia del mes y listo" |
| Estado del pago, comprobantes y conciliación | 3 | R039: "el señor de la porteria a veces no sabe si ya pague" · R011: "toca mandar el soporte por correo y esperar que respondan" |
| Fila o datáfono fallando en taquilla | 2 | R030: "hacer fila en la taquilla los primeros dias del mes, unos 20 min" |
| Cupo informal o perdido | 2 | R020: "el cupo es de palabra, si un dia me demoro se lo dan a otro" |
| Pide explícitamente pagar con Flypass | 2 | R005: "en la app de Flypass ya pago los peajes y no entiendo por que el parqueadero no" |
| Fecha de corte vs. flujo de ingresos | 1 | R027: "Deberian dejar escoger la fecha" |
| Sin recordatorio, recibo en papel | 1 | R036 |

El olvido aparece de forma espontánea solo una vez (R036, 1/21).

## Insights, priorizados por impacto

1. **El dolor es el pago presencial atado al horario de la taquilla, no el olvido** — 8/13 atrasos y
   8 menciones abiertas (taquilla + fila/datáfono). Replantea la oportunidad.
2. **El medio de pago predice el atraso mejor que el segmento** — taquilla 10/14 vs. resto 3/22.
3. **El débito de $9.900 solo atrae a quien ya es usuario Flypass** — 5/5; 0/7 entre los atrasados sin
   tag. El modelo de comisión choca con el objetivo de traer usuarios nuevos.
4. **El recargo es la consecuencia real; perder el cupo es raro pero el temor es alto** — recargo 5/9 en
   el comercial; temor ≥ "A veces" 8/10.
5. **El estado del pago es un dolor secundario** (3 menciones), ligado a la creencia 6.

## Contraste con el primer dataset ([2026-12-09-1832](2026-12-09-1832-mensualidades-parqueadero.md))

| | Dataset 1 | Dataset 2 |
|---|---|---|
| Calificadas (inst · com) | 36 (16 · 15) | 36 (19 · 11) |
| Comercial que pagó tarde | 10/15 (67 %) | 9/11 (82 %) |
| "No pudo ir a pagar" como causa | 5/13 (38 %) | 8/13 (62 %) |
| Liquidez como causa | 4/13 | 1/13 |
| Olvido como causa | 3/13 | 2/13 |
| Elige débito Flypass $9.900 | 7/31 (23 %) | 5/31 (16 %) |
| De ellos, ya usuarios Flypass | 6/7 | 5/5 |

Misma dirección en ambos. La diferencia es la liquidez, mucho menor aquí: no es una causa estable entre
muestras y conviene explorarla en entrevistas antes de descartarla.

## "Por qués" para entrevistas de seguimiento

- ¿Por qué quien no alcanza la taquilla no paga por transferencia: no se la aceptan, o no confía?
- ¿Qué precio o formato aceptaría quien hoy no tiene tag?
- ¿Pesa más el recargo o el temor a perder el cupo?
- ¿Cómo funcionan los cupos "de palabra" con lista de espera?

## Grupo de reclutamiento (aceptaron conversar, R1 = No)

Contacto en el CSV de resultados. R016 queda fuera (trabaja en el sector; no aceptó de todos modos).

- **Contradicen la creencia (primero):** R033 (comercial, efectivo, nunca tarde ni preocupado — el perfil
  prioritario del diseño) · R020 (comercial, transferencia, nunca tarde, pero teme perder un cupo "de
  palabra").
- **Pagan tarde, pero no por olvido:** R002, R008, R022 (perdió el cupo), R040, R017, R032, R005 (horario
  de taquilla o viaje) · R027 (liquidez y fecha de corte).
- **Confirman el olvido:** ninguno en el grupo. R011 y R036 se atrasaron por olvido pero no aceptaron
  conversar.

## Contraste con creencias del overview (sin anotar — datos sintéticos)

- Creencias 3 y 4: apuntarían a `weakened` en el mecanismo del olvido; la 3 también en el dolor.
- Creencia 2: en duda con $9.900.
- Creencia 6: el estado del pago aparece como dolor secundario.
- No se anota nada en `overview.md` mientras los datos sean sintéticos.
