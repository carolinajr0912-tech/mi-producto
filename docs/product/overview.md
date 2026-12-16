# Flypass parqueaderos

mode: existing · commercial
version: 2 (2026-12-10) · la V1 está en el commit e545239

Flypass parqueaderos es un servicio de movilidad que permite salir de un parqueadero sin hacer fila,
con pago por uso y sin contacto. Al entrar, el usuario recibe una notificación push de servicio en curso;
al salir, el sistema debita automáticamente la tarifa del parqueadero y la comisión Flypass, y en máximo
10 minutos llegan al email las facturas electrónicas de ambos cobros. Solo exige que el usuario tenga
saldo en su cuenta.

## Para quién

Personas bancarizadas, con fondos en su medio de pago, que valoran su tiempo y visitan con frecuencia
lugares donde se cobra el parqueadero: centros comerciales, hoteles, universidades, plazas de mercado y
entidades de salud. El núcleo actual son los usuarios de centros comerciales, el formato donde el
producto se popularizó primero.

## Lo que sabemos

- El producto está en operación, con usuarios reales — confirmado por el equipo de producto (2026-12-08).
- Comisión Flypass: $700 COP por transacción, IVA incluido, vigente desde 2025 — decisión de precio.
- La activación ocurre al completar el onboarding en la app y registrar un medio de pago —
  `Product overview/Product overview parking Flypass_20261208.docx`.
- Una cuenta admite varias placas (varios vehículos de un hogar) — mismo documento.
- Hay usuarios con débito automático y otros con saldo por recarga — confirmado por el equipo de producto.
- No contamos aún con datos de uso, retención ni motivos de abandono: todo lo que sigue es creencia.

## Apuestas en mente

- Aumentar la transaccionalidad: que los usuarios actuales usen Flypass siempre que parquean y sepan que
  ya está en otros formatos comerciales e institucionales.
- Mensualidades: hoy el producto es solo pago por uso, y hay personas que pagan su parqueadero por mes.
  Explorado el 2026-12-10: cuatro alternativas van a testeo
  ([solutions.md](opportunities/mensualidades-parqueadero/solutions.md)).
- Factura con NIT (posible oportunidad, sin enmarcar): 6 de 12 mensualistas entrevistados necesitan la
  factura a nombre de su empresa y la reciben tarde o mal; 4 tuvieron pérdidas concretas
  [docs/product/evidence/insights/2026-12-10-1837-entrevistas-mensualidades.md]. Flypass ya entrega
  factura electrónica en ≤ 10 minutos.

## Creencias no verificadas

Ordenadas por impacto × incertidumbre — la primera es la siguiente a atacar.

1. [opportunity: mensualidades-parqueadero] [viability] Los 13 integradores tecnológicos habilitados con Flypass gestionan en conjunto ≥ 5.000 mensualidades — no solo las 1.000+ conocidas de The Parking.
2. [product] [viability] Una parte relevante de quienes pagan mensualidad de parqueadero pagaría a través de Flypass un plan mensual que incluya una comisión, en lugar de pagarlo directamente al parqueadero.
3. [opportunity: mensualidades-parqueadero] [value] Los profesionales que pagan mensualidad en el parqueadero de su trabajo han pagado tarde o temido perder su cupo por olvido al menos una vez en el último año, y lo viven como un riesgo suficiente para registrarse en Flypass y dejar un medio de pago para asegurarlo. — señal secundaria, sin estado: en las universidades revisadas la mensualidad se cobra por descuento de nómina, sin mora ni pérdida de cupo por pago tardío; no aplica a parqueaderos
   comerciales [docs/product/evidence/research/2026-12-08-1428-investigacion-mercado-flypass.md] (2026-12-08)
   — weakened by docs/product/evidence/insights/2026-12-10-1837-entrevistas-mensualidades.md (2026-12-09;
   ruta actualizada el 2026-12-10: el archivo se renombró y su procedencia pasó a `real`)
4. [opportunity: mensualidades-parqueadero] [value] Los profesionales que pagan mensualidad en un parqueadero comercial o de terceros cerca de su trabajo (sin descuento por nómina) han pagado tarde o temido perder su cupo por olvido al menos una vez en el último año, y lo viven como un riesgo suficiente para registrarse en Flypass y dejar un medio de pago para asegurarlo.
   — weakened by docs/product/evidence/insights/2026-12-10-1837-entrevistas-mensualidades.md (2026-12-10):
   7 de 10 comerciales pagaron tarde, pero solo 2 de 7 por olvido (3 por liquidez); el temor a perder el cupo aparece solo donde hubo lista de espera. Que el riesgo baste para registrarse en Flypass sigue sin probarse.
5. [product] [value] Los usuarios actuales no usan Flypass en universidades, clínicas, hoteles u otros
   formatos principalmente porque no saben que está disponible allí — no porque prefieran pagar de otra  forma ni porque no frecuenten esos lugares.
6. [opportunity: mensualidades-parqueadero] [viability] The Parking y los dueños de los parqueaderos aceptan recibir la mensualidad vía Flypass con conciliación diaria y estado de pago actualizado el mismo día.
7. [product] [value] Una sola mala experiencia a la salida (la talanquera no abre, o el saldo por
   recarga no alcanza) basta para que el usuario deje de usar el servicio.
8. [product] [viability] Los usuarios perciben que la comisión de $700 vale el tiempo que ahorran; la
   comisión no es la causa principal de abandono.
9. [product] [value] Los usuarios eligen Flypass sobre todo para ahorrar tiempo y no hacer fila al salir, y quienes aprendieron a usarlo en centros comerciales son quienes más lo recomiendan.
10. [feature: pago-mensualidad-app] [value] Al menos el 15 % de los mensualistas de The Parking que pagan en taquilla o por link y no tienen Flypass se registra y paga una mensualidad por la app cuando se le ofrece.
    — weakened by [solution-tests](opportunities/mensualidades-parqueadero/solution-tests.md) (2027-01-06)
11. [feature: pago-mensualidad-app] [feasibility] El pago manual y el cobro automático opcional, con cargo a tarjeta de crédito además del saldo, se construyen como un solo desarrollo dentro de un mes y $30 M.
12. [feature: politica-operador-pago-flexible] [value] Con pago fuera de taquilla y días de gracia, los atrasos con recargo o bloqueo no caen de forma visible frente a hoy.
13. [feature: recordatorio-corte] [value] Los mensualistas sin Flypass se registran en Flypass para
    recibir un recordatorio del corte.
14. [feature: red-seguridad-talanquera] [viability] Los dueños de los parqueaderos de The Parking aceptan no bloquear al mensualista vencido y cobrarle por uso vía Flypass.
15. [feature: politica-operador-pago-flexible] [viability] The Parking y al menos un dueño de su cartera aceptan aplicar, en al menos un parqueadero, el pago fuera de taquilla y días de gracia antes del recargo o el bloqueo.
16. [feature: pago-mensualidad-app] [value] En los parqueaderos de The Parking con lista de espera, al menos el 15 % de los mensualistas que pagan en taquilla o por link y no tienen Flypass se registra con medio de pago cuando se le ofrece pagar la mensualidad en la app, con una oferta que desde el computador lo pasa al celular.
17. [feature: pago-mensualidad-app] [viability] Con la comisión de $9.900 por mensualidad visible en la oferta, al menos el 15 % de los mensualistas de parqueaderos con lista de espera que no tienen Flypass se registra con medio de pago.
    — señal en contra: 0 de 7 atrasados sin tag eligieron un débito de $9.900 en la encuesta
    [docs/product/evidence/insights/2026-12-09-1923-encuesta-v2-mensualidades.md] (`synthetic`)
18. [feature: pago-mensualidad-app] [feasibility] El pago manual y el cobro automático opcional con cargo al saldo Flypass, con conciliación diaria con The Parking y factura electrónica a nombre del usuario, se construyen en un mes y $30 M. — reemplaza a la creencia 11 para la versión de la spec, sin tarjeta de crédito; la factura se agregó el 2026-12-16. Se prueba en T5.
19. [feature: pago-mensualidad-app] [value] Al menos el 40 % de los mensualistas que se registran desde la oferta paga su primera mensualidad por la app, con cargo al saldo.
20. [feature: pago-mensualidad-app] [usability] Quienes activan el cobro automático y tienen saldo por recarga, no débito automático, tienen saldo suficiente el día del cobro en al menos 9 de cada 10 cobros.

## Cambios en la V2 (2026-12-10)

- Creencia 4 anotada como `weakened` con las 12 entrevistas reales: el olvido explica 2 de 7 atrasos.
- Creencia 3: se actualiza la ruta de su evidencia (archivo renombrado; procedencia pasó a `real`).
- Se registran las creencias 10 a 14: la más riesgosa de cada alternativa que va a testeo, de
  [solutions.md](opportunities/mensualidades-parqueadero/solutions.md). Quedan al final, sin reordenar
  por impacto × incertidumbre.
- Apuestas en mente: se enlaza la exploración de mensualidades y se agrega la factura con NIT como
  posible oportunidad.
- 2026-12-14: se registra la creencia 15 (viabilidad de A2), que se prueba primero en
  [solution-tests.md](opportunities/mensualidades-parqueadero/solution-tests.md), T3.
- 2026-12-16: se registra la creencia 16, la versión cambiada de A1 después de T1 (`change`): solo
  parqueaderos con lista de espera y paso del computador al celular. Se prueba en
  [solution-tests.md](opportunities/mensualidades-parqueadero/solution-tests.md), T6.
- 2026-12-16: se registran las creencias 17 a 20, de la
  [spec de pago-mensualidad-app](features/pago-mensualidad-app/spec.md): comisión de $9.900, alcance
  técnico sin tarjeta de crédito, pago después del registro y saldo para el cobro automático. La 17 se
  prueba en T6, cuya página de oferta ahora muestra la comisión.
