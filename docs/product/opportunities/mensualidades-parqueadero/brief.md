---
slug: mensualidades-parqueadero
status: framing
created: 2026-12-08 13:32
source: Oportunidad/Oportunidad mensualidades parking.docx
---

# Oportunidad — Mensualistas que arriesgan perder su cupo por olvidar el pago

> Llegó como: "Captar nuevos usuarios en parqueaderos Flypass, a través de la incorporación del pago de
> mensualidades a través de Flypass." — "captar nuevos usuarios" es el resultado de negocio; "pago de
> mensualidades vía Flypass" es una solución, aparcada abajo como idea candidata.

## Enunciado

Los profesionales que pagan la mensualidad del parqueadero de su lugar de trabajo (médicos, docentes,
empleados de clínicas y universidades, abogados) olvidan pagarla a tiempo y arriesgan perder un cupo
escaso del que dependen a diario.

**Por qué ahora:** Flypass ya está habilitado con 13 integradores tecnológicos; uno de ellos (The Parking)
gestiona más de 1.000 mensualidades y sería el integrador del MVP. Hoy el producto solo cubre pago por
uso, así que este segmento no es usuario de Flypass.

## Segmento y personas

**Segmento:** profesionales que pagan mensualidad en el parqueadero donde trabajan y hoy no usan Flypass.

| Persona | Tipo | ¿Sufre el problema? |
|---|---|---|
| Jorge Iván Mejía *(derivada, datos sintéticos, baja confianza)* | primary de esta oportunidad | Sí — paga en taquilla y se atrasa por el horario, no por olvido; le cobran recargo |
| Andrés Felipe Restrepo | primary del pago por uso, no de esta oportunidad | No — paga por uso en centros comerciales |
| Gloria Inés Cárdenas | secondary | No — parqueo ocasional en clínicas |
| Carlos Mario Ospina | tertiary | No lo sufre, pero responde la viabilidad: decide si el integrador construye la integración |
| Paola Andrea Gutiérrez | negative | No — flota empresarial, fuera de alcance |
| Sandra Milena Toro *(derivada, datos sintéticos, baja confianza)* | negative para esta oportunidad | No — se la descuentan por nómina, "se cobra sola" |

**Persona faltante (cubierta provisionalmente, 2026-12-10):** Jorge Iván Mejía se derivó de la encuesta
sintética v2. Rehacerla con la encuesta y las entrevistas reales. Ojo: los datos sintéticos apuntan a que el
dolor está en quien **paga en taquilla sin nómina** (comercial o institucional), no en todo mensualista del
lugar de trabajo — el segmento de arriba no se ha cambiado mientras los datos sean sintéticos.

## Señales

| Señal | Procedencia | Fuente |
|---|---|---|
| The Parking gestiona más de 1.000 mensualidades (1 de 13 integradores habilitados) | anecdótica | Conversaciones informales con colaboradores de The Parking, sin registro |
| La mensualidad es un recurso escaso: si no se paga a tiempo se puede perder | anecdótica | Conversaciones informales con usuarios y con The Parking, sin registro |
| Los mensualistas suelen olvidar el pago | anecdótica | Conversaciones informales con usuarios, sin registro |
| Tiquete promedio por uso $8.500 vs. mensualidad $210.000 | anecdótica | Conversaciones informales con colaboradores de The Parking, sin registro |

> Son conversaciones informales sin registro (revisión 2026-12-08): no hay transcripciones que guardar
> en `docs/product/evidence/`. Valen como anécdota hasta tener evidencia primaria nueva.

## Resultado de negocio

Modo `commercial`. **Adquisición:** nuevos usuarios activados (onboarding completo + medio de pago
registrado) que llegan a Flypass por la mensualidad. El ingreso por comisión sobre un tiquete de
$210.000 es secundario.

## Restricciones (hechos, no decisiones de solución)

- Presupuesto máximo: COP $30 M.
- Implementación en un mes.
- MVP con un solo integrador: The Parking.
- En algunos casos hay que negociar con el Cliente/Aliado (dueño del parqueadero) para que acepte el pago
  de la mensualidad.
- Conciliaciones diarias; el estado de pago del usuario debe actualizarse el mismo día.
- Límites: facilidad de uso, accesibilidad, privacidad, seguridad financiera y facturación electrónica
  garantizada al usuario.
- El producto exige saldo en la cuenta Flypass (overview).

## Creencias (registradas en `overview.md`)

- [opportunity: mensualidades-parqueadero] [viability] Los 13 integradores habilitados gestionan en
  conjunto ≥ 5.000 mensualidades.
- [product] [viability] Una parte relevante de quienes pagan mensualidad de parqueadero pagaría a través
  de Flypass un plan mensual que incluya una comisión… *(creencia de producto ya registrada)*
- [opportunity: mensualidades-parqueadero] [value] Los profesionales mensualistas han pagado tarde o
  temido perder su cupo por olvido al menos una vez en el último año, y lo viven como un riesgo
  suficiente para registrarse en Flypass y dejar un medio de pago para asegurarlo. *(señal secundaria:
  en universidades se cobra por nómina, sin mora — ver overview)*
- [opportunity: mensualidades-parqueadero] [value] Los profesionales que pagan mensualidad en un
  parqueadero comercial o de terceros cerca de su trabajo (sin descuento por nómina) han pagado tarde o
  temido perder su cupo por olvido al menos una vez en el último año, y lo viven como un riesgo
  suficiente para registrarse en Flypass y dejar un medio de pago. *(agregada en la revisión 2026-12-08)*
- [opportunity: mensualidades-parqueadero] [viability] The Parking y los dueños de los parqueaderos
  aceptan recibir la mensualidad vía Flypass con conciliación diaria y estado de pago actualizado el
  mismo día.

## Agenda de investigación

| Creencia | Instrumento más barato | Decisión que desbloquea | Para cuándo |
|---|---|---|---|
| Tamaño de mercado ≥ 5.000 | `/research-market` + consulta directa a los 12 integradores restantes por su número de mensualidades | Invertir más allá del MVP o quedarse en The Parking | 2026-12-15 |
| Aceptación de The Parking y dueños | Conversación con The Parking + 2–3 dueños de parqueaderos de su cartera, sobre conciliación diaria y quién absorbe la comisión | Si el MVP es viable operativamente en el mes | 2026-12-15 |
| Valor: el olvido/riesgo de cupo motiva registrarse | Encuesta a mensualistas de The Parking (`/design-survey`) + entrevistas a opt-ins (`/design-interview`); guardar las entrevistas ya hechas en `evidence/` | Seguir a `/explore-solutions` o descartar la oportunidad | 2026-12-18 |
| Pagarían con comisión | Misma encuesta, con pregunta de disposición a pagar con montos concretos | Modelo de comisión y precio de la mensualidad vía Flypass | 2026-12-18 |

## Ideas candidatas — *no evaluadas*

- Pagar la mensualidad del parqueadero a través de Flypass.
- Débito automático mensual de la mensualidad con cargo a la cuenta Flypass.

Son el conjunto inicial de `/explore-solutions`, no una lista corta.
