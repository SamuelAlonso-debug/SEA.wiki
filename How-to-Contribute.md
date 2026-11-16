# Cómo contribuir

## Flujo de ramas
- `master` = producción. `stage` = integración. No hay más ramas permanentes.
- Rama de trabajo desde `stage`: `feat/<issue>-<tema>`, `fix/<issue>-<tema>`, `chore/<issue>-<tema>`.
- PR a `stage`, merge por squash. Título en Conventional Commits: `tipo(scope): resumen`.
- Promoción a `master`: PR `stage → master` con título exacto `chore(release): promote stage to master`. Exenta de tamaño, issue y criterios. Merge commit (decisión pendiente del owner: el ruleset exige historia lineal).
- Dependabot abre PRs contra `stage`.

## Issue primero
- Toda PR cierra o referencia una issue (`Closes #N` o `Refs #N`).
- La issue fija alcance (**Toca** / **Excluye**), contrato de errores, criterios de aceptación y criticidad. Lo que no está en la issue va a otra issue.
- Hallazgos durante la implementación: issue nueva enlazada, no se arreglan en la misma PR.

## PR guard (CI)
Falla la PR si:
- Cambia más de 550 líneas (sin lockfiles).
- Falta `Closes #N`, la sección `## Criterios de aceptación` con todas las casillas marcadas, o `## Dudas y hallazgos` vacía.
- Algún commit lleva trailers (`Co-authored-by`, `Signed-off-by`…). Dependabot queda exento.
- Añade documentos (`.md`, `.pdf`, …) fuera de `README.md` y `.github/`: la documentación vive en esta wiki.
- PR a `master` desde una rama distinta de `stage`.

## Código
- Identificadores en inglés; mensajes de usuario y comentarios en español.
- Comentarios solo cuando explican un porqué. Sin código muerto ni comentado.
- Antes de añadir una dependencia: código existente → Node/stdlib → dependencia ya instalada → cambio mínimo. Nunca a costa de validación, seguridad o accesibilidad.
- Validación con Zod en body, params y query. Errores sin detalles internos (`message` fijo, `errors: issues`).
- Dinero en centavos enteros al calcular (`computeTotals`). Escrituras de stock condicionales (`updateMany` con guarda) dentro de transacción con `withRetry`.

## Tests
Según criticidad de la issue: ver [Testing-Strategy](Testing-Strategy).
