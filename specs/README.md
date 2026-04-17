# specs/ — Convención de especificaciones

Esta carpeta contiene todas las specs del proyecto Orclic.
Ningún código de aplicación se escribe sin una spec aprobada en esta carpeta.

---

## Estructura de nombres

```
specs/
  NNN-nombre-corto/
    spec.md          ← documento principal (obligatorio)
    plan.md          ← plan de implementación (se crea después de aprobar spec)
    tasks.md         ← lista de tareas derivadas del plan
    decisions.md     ← decisiones y alternativas descartadas (opcional)
```

- `NNN` es un número secuencial de tres dígitos con ceros a la izquierda:
  `001`, `002`, `003`, …
- `nombre-corto` describe la feature en kebab-case, sin artículos.
- Ejemplos: `001-agendamiento-publico/`, `002-auth-staff/`, `003-fichas-clinicas/`

---

## Ciclo de vida de una spec

```
borrador → en revisión → aprobada → en desarrollo → completada
```

El estado actual se indica en el encabezado de `spec.md` (ver plantilla).

---

## Plantilla de spec.md

```markdown
# NNN — Nombre de la feature

**Estado:** borrador | en revisión | aprobada | en desarrollo | completada
**Autor:** nombre
**Fecha:** YYYY-MM-DD
**Tablas afectadas:** (lista de tablas de BD involucradas)

## Contexto

Por qué existe esta feature y qué problema resuelve.

## Criterios de aceptación

- [ ] CA-1: descripción verificable
- [ ] CA-2: …

## Casos borde

- ¿Qué pasa si…?

## Esquema de datos

Cambios en la base de datos (migraciones, nuevas columnas, índices).

## Riesgos e implicaciones legales

Considera Ley 19.628, Ley 20.584, RLS, cifrado si aplica.

## Fuera de alcance

Qué NO se resuelve en esta spec.
```

---

## Reglas

1. Una spec por feature o flujo significativo.
2. La spec debe estar en estado **aprobada** antes de crear `plan.md`.
3. `plan.md` debe existir antes de escribir cualquier código.
4. Los tests se escriben antes de la implementación (TDD).
5. Al completar la feature, actualizar el estado a `completada` y registrar
   qué criterios de aceptación se verificaron y cómo.
