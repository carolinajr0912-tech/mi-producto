# Flypass parqueaderos

mode: existing · commercial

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

## Creencias no verificadas

Ordenadas por impacto × incertidumbre — la primera es la siguiente a atacar.

1. [opportunity: mensualidades-parqueadero] [viability] Los 13 integradores tecnológicos habilitados con
   Flypass gestionan en conjunto ≥ 5.000 mensualidades — no solo las 1.000+ conocidas de The Parking.
2. [product] [viability] Una parte relevante de quienes pagan mensualidad de parqueadero pagaría a través
   de Flypass un plan mensual que incluya una comisión, en lugar de pagarlo directamente al parqueadero.
3. [opportunity: mensualidades-parqueadero] [value] Los profesionales que pagan mensualidad en el
   parqueadero de su trabajo han pagado tarde o temido perder su cupo por olvido al menos una vez en el
   último año, y lo viven como un riesgo suficiente para registrarse en Flypass y dejar un medio de pago
   para asegurarlo. — señal secundaria, sin estado: en las universidades revisadas la mensualidad se cobra
   por descuento de nómina, sin mora ni pérdida de cupo por pago tardío; no aplica a parqueaderos
   comerciales [docs/product/evidence/research/2026-12-08-1428-investigacion-mercado-flypass.md] (2026-12-08)
   — weakened by docs/product/evidence/insights/2026-12-09-1945-entrevistas-ensayo-v2-mensualidades.md (2026-12-09)
4. [opportunity: mensualidades-parqueadero] [value] Los profesionales que pagan mensualidad en un
   parqueadero comercial o de terceros cerca de su trabajo (sin descuento por nómina) han pagado tarde o
   temido perder su cupo por olvido al menos una vez en el último año, y lo viven como un riesgo
   suficiente para registrarse en Flypass y dejar un medio de pago para asegurarlo.
5. [product] [value] Los usuarios actuales no usan Flypass en universidades, clínicas, hoteles u otros
   formatos principalmente porque no saben que está disponible allí — no porque prefieran pagar de otra
   forma ni porque no frecuenten esos lugares.
6. [opportunity: mensualidades-parqueadero] [viability] The Parking y los dueños de los parqueaderos
   aceptan recibir la mensualidad vía Flypass con conciliación diaria y estado de pago actualizado el
   mismo día.
7. [product] [value] Una sola mala experiencia a la salida (la talanquera no abre, o el saldo por
   recarga no alcanza) basta para que el usuario deje de usar el servicio.
8. [product] [viability] Los usuarios perciben que la comisión de $700 vale el tiempo que ahorran; la
   comisión no es la causa principal de abandono.
9. [product] [value] Los usuarios eligen Flypass sobre todo para ahorrar tiempo y no hacer fila al salir,
   y quienes aprendieron a usarlo en centros comerciales son quienes más lo recomiendan.
