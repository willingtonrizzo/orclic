# Orclic — Contexto completo del proyecto

## Negocio

**Orclic** es un micro-SaaS de agendamiento online para clínicas dentales pequeñas
en Santiago de Chile (1–5 dentistas). El mercado objetivo son clínicas que hoy
gestionan sus citas por WhatsApp o libreta física y quieren digitalizar el proceso
sin incorporar sistemas complejos ni costosos.

**Propuesta de valor:**
- Agendamiento 24/7 sin intervención humana
- Recordatorios automáticos por WhatsApp (reducción de no-shows)
- Ficha clínica digital por paciente
- Multi-clínica desde el día uno (cada clínica es un tenant aislado)

**Modelo de negocio:** SaaS mensual por clínica. MVP gratuito para validación.

---

## Stack técnico

| Capa | Tecnología |
|---|---|
| Framework | Next.js 15+ (App Router, React 19) |
| Lenguaje | TypeScript estricto (`strict: true`, sin `any`) |
| Estilos | Tailwind CSS + shadcn/ui |
| Base de datos | Supabase (PostgreSQL) con Row Level Security |
| Auth | Supabase Auth (magic link para pacientes, password para staff) |
| Emails | Resend |
| WhatsApp | Twilio WhatsApp Business API |
| Validación | Zod (todo input externo) |
| Tests unitarios | Vitest |
| Tests E2E | Playwright |
| CI/CD | GitHub Actions |

**IMPORTANTE — Next.js 15:** Esta versión tiene breaking changes. Antes de escribir
cualquier código, leer la guía relevante en `node_modules/next/dist/docs/`.
Respetar los avisos de deprecación.

---

## Roles y permisos

| Rol | Acceso |
|---|---|
| `admin_clinica` | Todo: configuración, agenda, fichas, facturación, usuarios |
| `dentista` | Su propia agenda y fichas de sus pacientes asignados |
| `recepcionista` | Agenda completa + crear/modificar citas; NO fichas clínicas |
| `paciente` | Magic link: ver sus propias citas y documentos adjuntos |

---

## Flujo principal del MVP

```
Landing pública
  → Elegir tratamiento (limpieza / blanqueamiento / ortodoncia / urgencia)
  → Preguntas filtro (2–3 según tratamiento)
  → Seleccionar día disponible
  → Seleccionar turno (mañana / tarde) y hora específica
  → Confirmar datos (nombre, RUT, teléfono)
  → Confirmación por WhatsApp
  → Recordatorio 24h antes
  → Recordatorio 2h antes
  → Opción de reagendar o cancelar desde link en WhatsApp
  → Post-cita: datos quedan en ficha del paciente
```

---

## Arquitectura de datos (multi-tenant)

- Cada clínica es un **tenant** identificado por `clinic_id` (UUID).
- **Todas** las tablas tienen columna `clinic_id` con RLS habilitado.
- Ninguna query puede omitir el filtro `clinic_id`.
- Los datos de salud (fichas clínicas) se cifran en reposo con extensión
  `pgcrypto` de PostgreSQL.
- Las fechas se almacenan en UTC; la UI convierte a `America/Santiago`.

### Tablas principales (borrador)

```
clinics            — tenants
users              — staff con rol
patients           — uno por clínica
appointments       — citas
treatment_types    — catálogo de tratamientos por clínica
availability_slots — bloques horarios de cada dentista
clinical_records   — fichas clínicas (acceso restringido)
documents          — archivos adjuntos (RX, presupuestos)
audit_log          — registro inmutable de cambios sensibles
```

---

## Decisiones de arquitectura

| Decisión | Elección | Razón |
|---|---|---|
| Auth pacientes | Magic link (sin contraseña) | Reducir fricción en flujo público |
| Auth staff | Email + password con MFA opcional | Seguridad sin sacrificar UX |
| Sesiones staff | Expiran tras 30 min de inactividad | Cumplimiento Ley 20.584 |
| Cifrado fichas | `pgcrypto` en PostgreSQL | Datos de salud = categoría especial Ley 19.628 |
| Multi-tenancy | RLS en Supabase | Aislamiento fuerte sin complejidad de infraestructura |
| Recordatorios | Twilio WhatsApp API | Canal preferido del segmento objetivo |
| Emails | Resend | DX superior, buen deliverability |
| Validación | Zod en todas las boundaries | Seguridad de tipos en runtime |
| Fechas | UTC en DB, `America/Santiago` en UI | Evitar bugs de DST |
| Lógica de negocio | Fuera de componentes React (en `src/lib`) | Testabilidad |

---

## Metodología de desarrollo: SDD (Spec-Driven Development)

El equipo sigue **SDD** de forma estricta:

```
SPEC (aprobada) → PLAN → TASKS → TESTS (escritos primero) → IMPLEMENTACIÓN
```

- **Ningún código se escribe sin spec aprobada.**
- Los tests se escriben antes de la implementación (TDD).
- Las specs viven en `specs/NNN-nombre/` (ver `specs/README.md`).
- Cada spec incluye: contexto, criterios de aceptación, casos borde, esquema
  de datos afectados y riesgos.

---

## Cumplimiento legal (Chile)

- **Ley 19.628** — Protección de datos personales: consentimiento explícito,
  derecho de acceso/rectificación/eliminación, datos de salud como categoría
  especial.
- **Ley 20.584** — Derechos del paciente: ficha clínica reservada, acceso solo
  a profesionales tratantes y al propio paciente.
- Audit log inmutable para toda operación sobre fichas clínicas.
- Sin transferencia de datos a terceros sin consentimiento explícito.

---

## Convenciones de código

- TypeScript `strict: true`, sin `any`.
- Zod para toda validación de input externo.
- No lógica de negocio en componentes React.
- Todas las funciones de negocio en `src/lib/`.
- Imports absolutos con alias `@/`.
- Commits pequeños y atómicos (Conventional Commits).
- Rate limiting en todos los endpoints públicos.
- Secrets únicamente en variables de entorno (`.env.local`, nunca en código).
