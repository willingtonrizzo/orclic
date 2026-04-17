# Constitución de Orclic

Estos principios son **inmutables**. Ninguna decisión de producto, plazo o
conveniencia técnica puede violarlos. Si una spec o tarea entra en conflicto
con cualquier punto de este documento, el punto de este documento prevalece.

---

## I. Cumplimiento legal (Chile)

### Ley 19.628 — Protección de datos personales

- Todo tratamiento de datos personales requiere consentimiento explícito e
  informado del titular.
- Los datos de salud son categoría especial: requieren consentimiento específico
  y medidas de seguridad reforzadas.
- Los pacientes tienen derecho de acceso, rectificación y eliminación de sus datos.
- Ningún dato personal se transfiere a terceros sin consentimiento explícito.
- El registro de actividad (audit log) sobre datos personales es obligatorio.

### Ley 20.584 — Derechos del paciente

- La ficha clínica es reservada. Solo acceden: el profesional tratante, el
  paciente titular y quien él autorice expresamente.
- El rol `recepcionista` no puede acceder a fichas clínicas bajo ninguna
  circunstancia.
- Cualquier acceso a fichas clínicas queda registrado en el audit log inmutable.
- El paciente puede solicitar copia de su ficha en cualquier momento.

---

## II. Seguridad de datos

- **Cifrado en reposo:** Los campos de ficha clínica se cifran con `pgcrypto`
  en PostgreSQL. La clave de cifrado nunca se almacena en la base de datos.
- **Cifrado en tránsito:** TLS obligatorio en toda comunicación. Sin excepciones.
- **Secrets en entorno:** Toda credencial, clave de API y secreto vive
  exclusivamente en variables de entorno. Jamás en código fuente, comentarios
  o logs.
- **Sesiones de staff:** Expiran automáticamente tras 30 minutos de inactividad.
- **Rate limiting:** Todos los endpoints públicos tienen rate limiting. Los
  endpoints de auth tienen límites más estrictos.
- **Audit log:** Registro inmutable de toda operación sobre fichas clínicas,
  cambios de rol y acciones administrativas. No puede modificarse ni eliminarse.

---

## III. Multi-tenancy estricto

- Cada clínica es un tenant identificado por `clinic_id` (UUID).
- **Todas** las tablas de la base de datos tienen columna `clinic_id`.
- Row Level Security (RLS) habilitado en **todas** las tablas sin excepción.
- Ninguna query puede omitir el filtro `clinic_id`. Toda función que acceda a
  la base de datos debe recibir o derivar `clinic_id` del contexto de sesión.
- Los datos de un tenant nunca son visibles para otro tenant bajo ninguna
  circunstancia, incluyendo queries administrativas.

---

## IV. Calidad de código

- **TypeScript estricto:** `strict: true` en `tsconfig.json`. El tipo `any`
  está prohibido. Si el compilador requiere un tipo, declararlo explícitamente.
- **Zod obligatorio:** Todo input externo (formularios, API routes, webhooks,
  variables de entorno) se valida con Zod antes de procesarse.
- **Sin lógica de negocio en componentes React:** Los componentes solo renderizan.
  La lógica vive en `src/lib/`. Los hooks de datos viven en `src/hooks/`.
- **Imports absolutos:** Siempre con alias `@/`. Sin imports relativos que
  atraviesen más de un nivel de directorio.

---

## V. Fechas y zonas horarias

- **Almacenamiento:** Todas las fechas se guardan en UTC en la base de datos.
- **Visualización:** La UI convierte UTC a `America/Santiago` usando la API
  nativa de `Intl` o `date-fns-tz`. Nunca hardcodear offsets (`-4`, `-3`).
- **Regla DST:** Usar siempre la zona nombrada, no el offset, para manejar
  correctamente el horario de verano chileno.

---

## VI. Testing

- **TDD:** Los tests se escriben antes de la implementación. Ninguna feature se
  marca como lista si los tests se escribieron después del código.
- **Test unitario obligatorio** para toda lógica de agendamiento y autenticación.
- **Coverage mínimo:** 70% en `src/lib/` medido con Vitest. El CI rechaza PRs
  que bajen el coverage.
- **Tests E2E** con Playwright para el flujo completo de agendamiento (happy
  path + cancelación + reagendamiento).

---

## VII. Metodología

- SDD (Spec-Driven Development) es el proceso de desarrollo. El flujo es:
  `SPEC aprobada → PLAN → TASKS → TESTS → IMPLEMENTACIÓN`.
- Ningún código de aplicación se escribe sin spec aprobada.
- Las decisiones de arquitectura se documentan en la spec correspondiente o
  en `AGENTS.md`.

---

*Última revisión: 2026-04-16*
