@AGENTS.md

# Instrucciones de trabajo — Claude Code

## Metodología obligatoria: SDD

Seguimos **Spec-Driven Development** de forma estricta. El flujo es:

```
SPEC aprobada → PLAN → TASKS → TESTS (primero) → IMPLEMENTACIÓN
```

1. **Nunca escribir código de la aplicación sin una spec aprobada.** Si se pide
   implementar algo sin spec, preguntar por ella o proponer una antes de continuar.
2. **Tests antes que implementación (TDD).** Escribir los tests que fallan, luego
   el código mínimo para que pasen.
3. Toda spec vive en `specs/NNN-nombre/` (ver `specs/README.md`).

## Protocolo antes de cualquier tarea de código

1. Leer la spec correspondiente en `specs/`.
2. Leer `constitution.md` — los principios ahí son inmutables.
3. Leer la guía relevante en `node_modules/next/dist/docs/` antes de escribir
   cualquier código Next.js. Esta versión tiene breaking changes.
4. Si la tarea afecta la base de datos, verificar que RLS esté contemplado y que
   `clinic_id` esté presente en todas las tablas involucradas.

## Commits

- Commits pequeños y frecuentes (Conventional Commits: `feat:`, `fix:`, `test:`,
  `chore:`, `docs:`, etc.).
- Un commit por cambio lógico, no por sesión de trabajo.
- Nunca commitear secrets, `.env.local` ni datos de pacientes de prueba reales.

## Calidad

- TypeScript `strict: true` — si aparece un `any`, reemplazarlo antes de continuar.
- Zod en toda validación de input externo.
- Coverage mínimo 70% en `src/lib/` antes de marcar una feature como lista.
- Rate limiting en endpoints públicos.
- Sesiones de staff expiran tras 30 min de inactividad.

## Context rot

Si detectas que el contexto de la conversación se ha degradado (respuestas
inconsistentes, contradicciones con specs anteriores, olvido de decisiones
de arquitectura), **avisar inmediatamente** antes de continuar.

## Lo que NO hacer

- No escribir código sin spec aprobada.
- No omitir `clinic_id` en ninguna query.
- No poner lógica de negocio en componentes React.
- No usar `any` en TypeScript.
- No hardcodear secrets.
- No asumir comportamiento de Next.js sin verificar la documentación local.
