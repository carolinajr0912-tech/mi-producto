# Correcciones

## 2026-12-08 — Persona terciaria (carlos-mario-ospina)

- **Artefacto:** `personas/carlos-mario-ospina.md`
- **Propuesta de la IA:** jefe de operaciones de parqueaderos de una red de clínicas y una universidad, como quien decide integrar Flypass y administra mensualidades.
- **Decisión humana:** se mantiene la persona y el tipo `tertiary`, pero el rol cambia a gerente de un integrador tecnológico (proveedor de software de control de acceso y cobro de parqueaderos).
- **Por qué:** quien decide si se integra o no con Flypass para mensualidades es el integrador tecnológico, no el operador del parqueadero.

## 2026-12-08 — Revisión de evidencia (primera)

Ventana: todo el repositorio (no había revisiones previas). Evidencia revisada:
`evidence/research/2026-12-08-1428-investigacion-mercado-flypass.md` (`source: secondary`). Ninguna creencia
cambió de estado; la creencia 3 recibió una nota secundaria y se agregó la creencia 4 (mensualistas de
parqueaderos comerciales).

- **Artefacto:** `overview.md` — sección "Lo que sabemos", comisión Flypass
  **Propuesta de la IA:** reescribir el hecho "$700 por transacción" con los dos planes publicados
  (Standard $700 por uso + $1.650 por recarga; Colpass $2.500 por uso).
  **Decisión humana:** se mantiene "$700 COP por transacción, IVA incluido".
  **Por qué:** en parqueaderos solo aplica la comisión de $700; los otros cobros no son del uso de parqueadero
  en el alcance de este producto.
- **Artefacto:** `opportunities/mensualidades-parqueadero/brief.md` — tabla de señales
  **Propuesta de la IA:** tratar las señales de "entrevistas con usuarios y con The Parking" como `real` y pedir
  sus transcripciones.
  **Decisión humana:** fueron conversaciones informales, sin registro.
  **Por qué:** no existen notas que guardar en `evidence/`; las señales cuentan como anécdota hasta tener
  evidencia primaria nueva.

## 2026-12-10 — Exploración de soluciones (mensualidades-parqueadero)

- **Artefacto:** `opportunities/mensualidades-parqueadero/solutions.md`, conjunto de alternativas
  **Propuesta de la IA:** mantener separados "pagar la mensualidad en la app Flypass" y "cobro automático
  por Flypass", porque la evidencia separa a quienes aceptan el cobro automático (los bloqueados) de
  quienes lo rechazan o lo condicionan (5 de 12).
  **Decisión humana:** fusionarlas en una sola alternativa, con el cobro automático como casilla opcional.
  **Por qué:** es el mismo desarrollo; solo cambia una casilla.
- **Artefacto:** `opportunities/mensualidades-parqueadero/solutions.md`, decisión
  **Propuesta de la IA:** testear solo A1 (pago en la app, manual o automático), o A1 y A4 en paralelo.
  A1 ataca las dos causas principales, cada pago es una activación y es la que mejor encaja con un mes y
  un solo integrador.
  **Decisión humana:** testear las cuatro alternativas (A1, A2, A3 y A4) antes de elegir.
  **Por qué:** no se indicó; completar cuando la PM lo explique.
